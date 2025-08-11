# API Integration Layer

*Primary Owner: Guilherme (Integration Lead)*

This document provides detailed implementation guidance for the API integration layer that connects Roman's AI system with the broader application infrastructure.

## Integration Architecture

The API integration layer serves as the bridge between Roman's AI components and the rest of the system, handling data persistence, notifications, external service calls, and error management.

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Chat Widget   │    │  Admin Dashboard│    │  External APIs  │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          └──────────────────────┼──────────────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   API Integration Layer │
                    │    (Guilherme's Domain) │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │     Roman's AI Engine   │
                    │  ┌─────────────────────┐│
                    │  │ Conversation        ││
                    │  │ Orchestrator        ││
                    │  └─────────────────────┘│
                    │  ┌─────────────────────┐│
                    │  │   AI Agents         ││
                    │  └─────────────────────┘│
                    └─────────────────────────┘
```

## Core Integration Components

### 1. Chat Message Processing Integration

The main integration point for processing chat messages from the widget.

```python
# /backend/api/v1/chat.py - Guilherme's primary responsibility

from fastapi import APIRouter, Depends, HTTPException, Header
from app.ai.core import ConversationOrchestrator
from app.services.notification import NotificationManager
from app.services.lead_management import LeadManager
from app.models.conversation import ConversationModel

router = APIRouter()

class ChatMessageProcessor:
    """
    Main integration class for processing chat messages
    
    Guilherme's Integration Responsibilities:
    1. Validate incoming requests and session management
    2. Interface with Roman's AI system
    3. Store conversation data in database
    4. Update lead information based on AI output
    5. Trigger notifications when criteria are met
    6. Handle errors and provide fallback responses
    """
    
    def __init__(self):
        self.ai_orchestrator = ConversationOrchestrator()  # Roman's system
        self.notification_manager = NotificationManager()
        self.lead_manager = LeadManager()
    
    async def process_chat_message(
        self,
        message: str,
        session_id: str,
        bot_id: str,
        metadata: dict,
        db: Session
    ) -> ChatMessageResponse:
        """
        Complete chat message processing workflow
        
        Guilherme's Integration Flow:
        1. Load conversation context and validate bot
        2. Call Roman's AI system for response generation
        3. Store conversation turn in database
        4. Update lead data with extracted information
        5. Handle notification triggers
        6. Return formatted response to widget
        """
        try:
            # 1. Context Loading and Validation
            context = await self._load_conversation_context(
                bot_id, session_id, db
            )
            
            # 2. AI Processing (Roman's domain)
            ai_response = await self.ai_orchestrator.process_message(
                message=message,
                session_id=session_id,
                context=context
            )
            
            # 3. Database Storage
            await self._store_conversation_turn(
                session_id=session_id,
                user_message=message,
                ai_response=ai_response,
                metadata=metadata,
                db=db
            )
            
            # 4. Lead Data Management
            if ai_response.extracted_data:
                await self._update_lead_information(
                    session_id=session_id,
                    extracted_data=ai_response.extracted_data,
                    ai_response=ai_response,
                    db=db
                )
            
            # 5. Notification Handling
            if ai_response.requires_notification:
                await self._handle_notification_triggers(
                    session_id=session_id,
                    ai_response=ai_response,
                    db=db
                )
            
            # 6. Response Formatting
            return self._format_chat_response(ai_response, session_id)
            
        except AIProcessingError as e:
            logger.error(f"AI processing failed: {e}")
            return self._generate_ai_fallback_response(message, session_id)
            
        except DatabaseError as e:
            logger.error(f"Database error in chat processing: {e}")
            # AI worked, but storage failed - still return AI response
            return self._format_chat_response(ai_response, session_id)
            
        except Exception as e:
            logger.error(f"Unexpected error in chat processing: {e}", exc_info=True)
            return self._generate_generic_fallback_response(session_id)

@router.post("/chat/{bot_id}/message")
async def send_message(
    bot_id: str,
    message: ChatMessageRequest,
    session_id: str = Header(..., alias="session-id"),
    user_agent: str = Header(None, alias="user-agent"),
    db: Session = Depends(get_db)
) -> ChatMessageResponse:
    """
    Main chat endpoint - processes messages through AI system
    
    Guilherme's API Implementation:
    - Request validation and sanitization
    - Rate limiting enforcement
    - Error handling and response formatting
    - Integration with Roman's AI components
    """
    # Input validation
    if not message.message or len(message.message.strip()) == 0:
        raise HTTPException(status_code=400, detail="Message cannot be empty")
    
    if len(message.message) > 2000:
        raise HTTPException(status_code=400, detail="Message too long")
    
    # Sanitize message
    sanitized_message = MessageValidator.validate_chat_message(message.message)
    
    # Process message
    processor = ChatMessageProcessor()
    response = await processor.process_chat_message(
        message=sanitized_message,
        session_id=session_id,
        bot_id=bot_id,
        metadata={
            'user_agent': user_agent,
            'timestamp': datetime.utcnow(),
            'ip_address': get_client_ip(request)  # For rate limiting
        },
        db=db
    )
    
    return response
```

### 2. Lead Management Integration

Manages lead data updates based on AI responses.

```python
# /backend/services/lead_management.py

class LeadManager:
    """
    Manages lead data lifecycle and updates
    
    Guilherme's Lead Management Responsibilities:
    1. Create leads from chat sessions when qualified
    2. Update lead information as AI extracts data
    3. Handle lead status transitions
    4. Manage duplicate detection and merging
    5. Trigger business logic based on lead changes
    """
    
    def __init__(self):
        self.duplicate_detector = DuplicateLeadDetector()
        self.lead_scorer = LeadScoringEngine()
    
    async def update_lead_from_ai_response(
        self,
        session_id: str,
        ai_response: ConversationResponse,
        db: Session
    ) -> Optional[Lead]:
        """
        Update or create lead based on AI response
        
        Guilherme's Update Logic:
        1. Check if lead exists for session
        2. Extract and validate new information
        3. Handle duplicate detection
        4. Update lead fields and calculate scores
        5. Trigger status changes if needed
        """
        try:
            # Get or create lead
            lead = await self._get_or_create_lead(session_id, db)
            
            # Update with extracted data
            updated_fields = await self._update_lead_fields(
                lead, ai_response.extracted_data, db
            )
            
            # Check for duplicates if contact info changed
            if any(field in updated_fields for field in ['phone', 'email']):
                await self._handle_duplicate_detection(lead, db)
            
            # Update qualification score
            lead.qualification_score = ai_response.qualification_score or 0.0
            
            # Handle status transitions
            await self._handle_lead_status_transitions(lead, ai_response, db)
            
            # Store conversation metadata
            lead.last_interaction = datetime.utcnow()
            lead.total_interactions = (lead.total_interactions or 0) + 1
            
            db.add(lead)
            await db.commit()
            
            logger.info(
                f"Lead updated from AI response",
                lead_id=lead.id,
                session_id=session_id,
                updated_fields=updated_fields,
                qualification_score=lead.qualification_score
            )
            
            return lead
            
        except Exception as e:
            logger.error(f"Error updating lead from AI response: {e}", exc_info=True)
            await db.rollback()
            return None
    
    async def _handle_lead_status_transitions(
        self,
        lead: Lead,
        ai_response: ConversationResponse,
        db: Session
    ):
        """
        Handle automatic lead status transitions based on AI analysis
        
        Guilherme's Status Transition Logic:
        - New -> Qualified (when qualification threshold met)
        - Any -> Emergency (when emergency detected)
        - Qualified -> Scheduled (when appointment made)
        """
        old_status = lead.status
        
        # Emergency override
        if ai_response.extracted_data.get('urgency') == 'emergency':
            lead.status = 'emergency'
            lead.priority = 'high'
        
        # Qualification threshold check
        elif (lead.qualification_score >= 0.8 and 
              lead.status == 'new' and
              self._has_minimum_contact_info(lead)):
            lead.status = 'qualified'
        
        # Log status changes
        if old_status != lead.status:
            logger.info(
                f"Lead status changed",
                lead_id=lead.id,
                old_status=old_status,
                new_status=lead.status,
                qualification_score=lead.qualification_score
            )
            
            # Create status change record
            status_change = LeadStatusChange(
                lead_id=lead.id,
                old_status=old_status,
                new_status=lead.status,
                changed_by='ai_system',
                reason=f'AI qualification score: {lead.qualification_score}',
                timestamp=datetime.utcnow()
            )
            db.add(status_change)
```

### 3. Notification Integration

Handles notification triggers based on AI decisions.

```python
# /backend/services/notification.py

class NotificationManager:
    """
    Manages all notification triggers and delivery
    
    Guilherme's Notification Responsibilities:
    1. Process notification triggers from AI system
    2. Format notifications for different channels
    3. Handle notification delivery and retries
    4. Track notification success/failure
    5. Manage notification preferences per company
    """
    
    def __init__(self):
        self.sms_service = TwilioSMSService()
        self.email_service = ResendEmailService()
        self.webhook_service = WebhookService()
    
    async def handle_ai_notification_trigger(
        self,
        ai_response: ConversationResponse,
        lead: Lead,
        company: Company,
        db: Session
    ):
        """
        Process notification triggers from AI system
        
        Guilherme's Notification Processing:
        1. Validate notification trigger from AI
        2. Check company notification preferences  
        3. Format notification content
        4. Deliver via configured channels
        5. Log delivery results
        """
        if not ai_response.requires_notification:
            return
        
        trigger_type = ai_response.notification_trigger
        
        try:
            # Determine notification urgency and channels
            notification_config = self._get_notification_config(
                trigger_type, company.settings
            )
            
            # Format notification data
            notification_data = self._format_notification_data(
                ai_response, lead, company, trigger_type
            )
            
            # Send notifications via configured channels
            delivery_tasks = []
            
            if notification_config.get('sms_enabled', False):
                delivery_tasks.append(
                    self._send_sms_notification(notification_data, company)
                )
            
            if notification_config.get('email_enabled', False):
                delivery_tasks.append(
                    self._send_email_notification(notification_data, company)
                )
            
            if notification_config.get('webhook_url'):
                delivery_tasks.append(
                    self._send_webhook_notification(notification_data, company)
                )
            
            # Execute all deliveries
            delivery_results = await asyncio.gather(
                *delivery_tasks, return_exceptions=True
            )
            
            # Log results
            await self._log_notification_results(
                trigger_type, lead.id, delivery_results, db
            )
            
        except Exception as e:
            logger.error(
                f"Error processing AI notification trigger: {e}",
                trigger_type=trigger_type,
                lead_id=lead.id,
                exc_info=True
            )
    
    def _get_notification_config(
        self, 
        trigger_type: str, 
        company_settings: dict
    ) -> dict:
        """
        Get notification configuration based on trigger type
        
        Guilherme's Configuration Logic:
        - Emergency triggers: All channels enabled
        - Qualified leads: Based on company preferences
        - Timeout triggers: Email only (less urgent)
        """
        base_config = company_settings.get('notifications', {})
        
        if trigger_type == 'emergency_service':
            return {
                'sms_enabled': True,
                'email_enabled': True,
                'webhook_url': base_config.get('webhook_url'),
                'priority': 'high'
            }
        elif trigger_type == 'lead_qualified':
            return {
                'sms_enabled': base_config.get('sms_qualified_leads', True),
                'email_enabled': base_config.get('email_qualified_leads', True),
                'webhook_url': base_config.get('webhook_url'),
                'priority': 'normal'
            }
        elif trigger_type == 'conversation_timeout':
            return {
                'sms_enabled': False,
                'email_enabled': base_config.get('email_timeouts', False),
                'webhook_url': base_config.get('webhook_url'),
                'priority': 'low'
            }
        
        return base_config

    async def _send_sms_notification(
        self, 
        notification_data: dict, 
        company: Company
    ) -> NotificationResult:
        """
        Send SMS notification via Twilio
        """
        try:
            # Format SMS message
            sms_message = self._format_sms_message(notification_data)
            
            # Send via Twilio
            result = await self.sms_service.send_message(
                to=company.phone,
                body=sms_message
            )
            
            return NotificationResult(
                channel='sms',
                success=True,
                provider_id=result.sid,
                delivery_time=datetime.utcnow()
            )
            
        except Exception as e:
            logger.error(f"SMS notification failed: {e}")
            return NotificationResult(
                channel='sms',
                success=False,
                error=str(e),
                delivery_time=datetime.utcnow()
            )
```

### 4. Error Handling and Fallbacks

Comprehensive error handling for AI integration.

```python
# /backend/services/error_handling.py

class AIIntegrationErrorHandler:
    """
    Handles errors in AI integration with appropriate fallbacks
    
    Guilherme's Error Handling Strategy:
    1. Classify errors by severity and recoverability
    2. Provide appropriate fallback