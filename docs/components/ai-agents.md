# AI Agents Implementation

*Primary Owner: Roman (AI Lead)*

This document provides detailed implementation guidance for the AI agent system that Roman will build.

## Agent Architecture Overview

The Clavardo AI system uses specialized agents that work together under a central orchestrator to handle different aspects of lead qualification conversations.

```
ConversationOrchestrator
├── LeadQualifierAgent (Primary)
├── AppointmentSchedulerAgent  
├── EscalationAgent
└── EmergencyResponseAgent
```

## Base Agent Class

All agents inherit from a common base class to ensure consistent interfaces:

```python
# /backend/ai/agents/base.py

from abc import ABC, abstractmethod
from typing import Dict, Any, Optional
from dataclasses import dataclass
from datetime import datetime

@dataclass
class AgentResponse:
    """
    Standardized response format from all agents
    """
    message: str
    extracted_data: Dict[str, Any]
    confidence_score: float
    next_action: str
    should_handoff: bool = False
    handoff_target: Optional[str] = None
    requires_notification: bool = False
    notification_trigger: Optional[str] = None
    agent_type: str = "base"
    processing_time: float = 0.0
    tokens_used: int = 0
    llm_provider: str = "unknown"

class BaseAgent(ABC):
    """
    Base class for all conversation agents
    
    Roman's Design Principles:
    - Each agent is stateless and relies on session state
    - All agents provide confidence scores for their decisions
    - Comprehensive error handling with graceful fallbacks
    - Clear interfaces for orchestrator integration
    """
    
    def __init__(self):
        self.agent_type = self.__class__.__name__
        self.llm_manager = LLMManager()
        self.performance_tracker = AgentPerformanceTracker()
    
    @abstractmethod
    async def process_message(
        self, 
        message: str, 
        session_state: 'SessionState',
        context: 'ConversationContext'
    ) -> AgentResponse:
        """
        Process user message and return agent response
        
        This is the main interface that all agents must implement
        """
        pass
    
    @abstractmethod
    def can_handle_message(
        self, 
        message: str, 
        session_state: 'SessionState',
        context: 'ConversationContext'
    ) -> float:
        """
        Return confidence score (0-1) for handling this message
        
        Used by orchestrator to select appropriate agent
        """
        pass
    
    async def _generate_response(
        self,
        prompt: str,
        context: 'ConversationContext',
        max_tokens: int = 500
    ) -> str:
        """
        Generate response using LLM with error handling
        """
        try:
            response = await self.llm_manager.generate_response(
                prompt=prompt,
                model_preference=context.llm_preference,
                max_tokens=max_tokens
            )
            return response.content
        except Exception as e:
            logger.error(f"LLM generation failed in {self.agent_type}: {e}")
            return self._get_fallback_response()
    
    def _get_fallback_response(self) -> str:
        """
        Provide fallback response when LLM fails
        """
        return "I apologize, but I'm having trouble processing your request right now. Let me connect you with someone who can help."
```

## Lead Qualifier Agent

The primary agent responsible for qualifying leads through natural conversation.

```python
# /backend/ai/agents/qualifier.py

class LeadQualifierAgent(BaseAgent):
    """
    Primary agent for lead qualification conversations
    
    Roman's Qualification Strategy:
    1. Establish rapport and understand customer needs
    2. Progressively collect required information
    3. Assess urgency and service requirements
    4. Maintain natural conversation flow
    5. Know when to hand off to other agents
    """
    
    def __init__(self, industry: str = 'roofing'):
        super().__init__()
        self.industry = industry
        self.required_fields = ['name', 'phone', 'service_type', 'urgency']
        self.optional_fields = ['email', 'address', 'property_type', 'preferred_contact_time']
        self.qualification_threshold = 0.8
        
        # Industry-specific keywords for urgency detection
        self.urgency_keywords = {
            'emergency': ['emergency', 'urgent', 'leak', 'water', 'storm', 'damage', 'collapsed'],
            'high': ['soon', 'asap', 'quickly', 'this week', 'problem'],
            'standard': ['quote', 'estimate', 'planning', 'thinking about', 'interested']
        }
    
    async def process_message(
        self, 
        message: str, 
        session_state: SessionState,
        context: ConversationContext
    ) -> AgentResponse:
        """
        Main qualification processing logic
        
        Roman's Implementation Flow:
        1. Extract any new information from the message
        2. Update lead data and assess completeness
        3. Determine next best question or action
        4. Generate natural, contextual response
        5. Calculate confidence and qualification scores
        6. Decide on handoffs or notifications
        """
        start_time = time.time()
        
        try:
            # 1. Information Extraction
            extracted_info = await self._extract_lead_information(
                message, session_state, context
            )
            
            # 2. Lead Data Updates
            updated_lead_data = self._merge_lead_data(
                session_state.lead_data, extracted_info
            )
            
            # 3. Qualification Assessment
            qualification_status = self._assess_qualification_status(updated_lead_data)
            
            # 4. Next Action Determination
            next_action = self._determine_next_action(
                updated_lead_data, qualification_status, context
            )
            
            # 5. Response Generation
            response_message = await self._generate_contextual_response(
                message, updated_lead_data, next_action, context
            )
            
            # 6. Scoring and Decision Making
            confidence_score = self._calculate_confidence_score(updated_lead_data)
            should_handoff = self._evaluate_handoff_conditions(
                updated_lead_data, qualification_status, message
            )
            notification_decision = self._evaluate_notification_triggers(
                updated_lead_data, qualification_status
            )
            
            processing_time = time.time() - start_time
            
            return AgentResponse(
                message=response_message,
                extracted_data=extracted_info,
                confidence_score=confidence_score,
                next_action=next_action['type'],
                should_handoff=should_handoff['should_handoff'],
                handoff_target=should_handoff.get('target_agent'),
                requires_notification=notification_decision['should_notify'],
                notification_trigger=notification_decision.get('trigger_type'),
                agent_type="LeadQualifierAgent",
                processing_time=processing_time
            )
            
        except Exception as e:
            logger.error(f"Error in LeadQualifierAgent: {e}", exc_info=True)
            return self._generate_error_response(message, context)
    
    async def _extract_lead_information(
        self, 
        message: str, 
        session_state: SessionState,
        context: ConversationContext
    ) -> Dict[str, Any]:
        """
        Extract structured lead information from message
        
        Roman's Extraction Strategy:
        - Use conversation context for better accuracy
        - Apply industry-specific extraction patterns
        - Validate extracted data for quality
        - Handle multiple extraction attempts for reliability
        """
        extraction_prompt = f"""
        Extract lead qualification information from this customer message in the {self.industry} industry.
        
        CUSTOMER MESSAGE: "{message}"
        
        CONVERSATION CONTEXT:
        {self._format_conversation_context(session_state.conversation_history)}
        
        CURRENT LEAD DATA:
        {json.dumps(session_state.lead_data, indent=2)}
        
        Extract these fields if explicitly mentioned or clearly implied:
        {{
            "name": "full customer name if provided",
            "phone": "phone number (format as (XXX) XXX-XXXX)",
            "email": "email address if valid",
            "service_type": "specific service needed (repair, replacement, inspection, etc.)",
            "urgency": "urgency level (emergency, high, standard, low)",
            "property_address": "property address if provided",
            "property_type": "type of property (residential, commercial, etc.)",
            "description": "description of the issue or need",
            "preferred_contact_time": "when customer prefers to be contacted"
        }}
        
        EXTRACTION RULES:
        - Only extract explicitly stated or clearly implied information
        - Validate phone numbers and email addresses
        - Assess urgency based on language and context
        - For {self.industry} industry, understand technical terms
        - Return empty fields if information not available
        
        Return valid JSON only:
        """
        
        try:
            response = await self.llm_manager.generate_response(
                extraction_prompt,
                model_preference='openai',
                task_type='extraction',
                max_tokens=300
            )
            
            extracted_data = json.loads(response.content)
            
            # Post-process and validate extracted data
            return self._validate_and_clean_extracted_data(extracted_data)
            
        except Exception as e:
            logger.warning(f"Information extraction failed: {e}")
            # Fallback to pattern-based extraction
            return self._pattern_based_extraction(message)
    
    def _assess_qualification_status(self, lead_data: Dict[str, Any]) -> Dict[str, Any]:
        """
        Assess how well qualified the lead is currently
        
        Roman's Qualification Criteria:
        - Required information completeness (60% weight)
        - Information quality and validation (25% weight)
        - Conversation engagement level (15% weight)
        """
        status = {
            'completeness_score': 0.0,
            'quality_score': 0.0,
            'engagement_score': 0.0,
            'overall_score': 0.0,
            'missing_required': [],
            'missing_optional': [],
            'is_qualified': False
        }
        
        # Calculate completeness score
        required_present = sum(1 for field in self.required_fields 
                             if field in lead_data and lead_data[field])
        status['completeness_score'] = required_present / len(self.required_fields)
        
        # Calculate quality score
        quality_points = 0
        total_quality_checks = 0
        
        if 'phone' in lead_data:
            total_quality_checks += 1
            if self._is_valid_phone_number(lead_data['phone']):
                quality_points += 1
        
        if 'email' in lead_data:
            total_quality_checks += 1
            if self._is_valid_email(lead_data['email']):
                quality_points += 1
        
        if total_quality_checks > 0:
            status['quality_score'] = quality_points / total_quality_checks
        
        # Overall qualification score
        status['overall_score'] = (
            status['completeness_score'] * 0.6 +
            status['quality_score'] * 0.25 +
            status['engagement_score'] * 0.15
        )
        
        # Determine missing fields
        status['missing_required'] = [
            field for field in self.required_fields
            if field not in lead_data or not lead_data[field]
        ]
        
        status['missing_optional'] = [
            field for field in self.optional_fields
            if field not in lead_data or not lead_data[field]
        ]
        
        # Qualification threshold check
        status['is_qualified'] = status['overall_score'] >= self.qualification_threshold
        
        return status
    
    def _determine_next_action(
        self,
        lead_data: Dict[str, Any],
        qualification_status: Dict[str, Any],
        context: ConversationContext
    ) -> Dict[str, Any]:
        """
        Determine the next best action in the conversation
        
        Roman's Action Priority:
        1. Emergency situations - get contact info immediately
        2. Missing required information - ask for next most important
        3. Qualified lead - move to scheduling or handoff
        4. Engagement - keep conversation flowing naturally
        """
        # Emergency detection - highest priority
        if lead_data.get('urgency') == 'emergency':
            if not lead_data.get('phone'):
                return {
                    'type': 'emergency_contact_collection',
                    'priority': 'critical',
                    'focus_field': 'phone',
                    'message_tone': 'urgent_helpful'
                }
            elif not lead_data.get('name'):
                return {
                    'type': 'emergency_contact_collection',
                    'priority': 'critical', 
                    'focus_field': 'name',
                    'message_tone': 'urgent_helpful'
                }
        
        # Required information collection
        if qualification_status['missing_required']:
            next_field = self._prioritize_missing_field(
                qualification_status['missing_required'], lead_data
            )
            return {
                'type': 'information_collection',
                'priority':