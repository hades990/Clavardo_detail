# API Architecture

## FastAPI Backend Structure

### Directory Organization

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI application entry point
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py           # Environment configuration
│   │   ├── security.py         # Authentication middleware
│   │   └── database.py         # Database connection and session management
│   ├── api/
│   │   ├── __init__.py
│   │   ├── deps.py             # Dependency injection utilities
│   │   └── v1/                 # API version 1 endpoints
│   │       ├── __init__.py
│   │       ├── chat.py         # Chat and conversation endpoints
│   │       ├── leads.py        # Lead management endpoints
│   │       ├── auth.py         # Authentication endpoints
│   │       ├── files.py        # File upload and management
│   │       └── webhooks.py     # External integration webhooks
│   ├── ai/                     # Roman's primary domain
│   │   ├── __init__.py
│   │   ├── core.py            # Main AI orchestration logic
│   │   ├── router.py          # AI-specific API endpoints
│   │   ├── agents/            # Individual AI agents
│   │   ├── prompts/           # Prompt template management
│   │   ├── extractors.py      # Data extraction utilities
│   │   └── helpers.py         # AI utility functions
│   ├── models/                 # SQLAlchemy ORM models
│   │   ├── __init__.py
│   │   ├── company.py
│   │   ├── user.py
│   │   ├── lead.py
│   │   └── conversation.py
│   ├── services/               # Business logic services
│   │   ├── __init__.py
│   │   ├── notification.py    # SMS/Email notification services
│   │   ├── file_storage.py    # File upload and storage services
│   │   ├── webhook.py         # External integration services
│   │   └── billing.py         # Stripe integration services
│   └── utils/                  # Shared utilities
│       ├── __init__.py
│       ├── validation.py      # Input validation utilities
│       └── helpers.py         # General utility functions
```

## Key API Endpoints

### Chat API (`/api/v1/chat`)

#### Send Message
```python
@router.post("/chat/{bot_id}/message")
async def send_message(
    bot_id: str,
    message: ChatMessage,
    session_id: str = Header(...),
    user_agent: str = Header(None),
    db: Session = Depends(get_db)
) -> ChatMessageResponse:
    """
    Process chat message and return AI response
    
    This endpoint:
    1. Validates bot configuration and session
    2. Stores user message in conversation history
    3. Processes message through AI engine (Roman's domain)
    4. Stores AI response
    5. Checks for lead qualification triggers
    6. Returns response to chat widget
    
    Rate limit: 60 requests per minute per IP
    """
    # Implementation handled by Guilherme
    pass
```

#### Initialize Chat Session
```python
@router.post("/chat/{bot_id}/initialize")
async def initialize_chat(
    bot_id: str,
    initialization_data: ChatInitialization,
    db: Session = Depends(get_db)
) -> ChatInitializationResponse:
    """
    Initialize new chat session with bot configuration
    """
    pass
```

#### Get Chat History
```python
@router.get("/chat/{session_id}/history")
async def get_chat_history(
    session_id: str,
    skip: int = 0,
    limit: int = 50,
    db: Session = Depends(get_db)
) -> ChatHistoryResponse:
    """
    Retrieve conversation history for a session
    """
    pass
```

### Lead Management API (`/api/v1/leads`)

#### List Leads
```python
@router.get("/leads")
async def get_leads(
    skip: int = 0,
    limit: int = 100,
    status: Optional[str] = None,
    urgency: Optional[str] = None,
    search: Optional[str] = None,
    current_user: User = Depends(get_current_active_user),
    db: Session = Depends(get_db)
) -> LeadsListResponse:
    """
    Retrieve leads for current user's company with filtering and pagination
    """
    pass
```

#### Get Lead Details
```python
@router.get("/leads/{lead_id}")
async def get_lead(
    lead_id: str,
    current_user: User = Depends(get_current_active_user),
    db: Session = Depends(get_db)
) -> LeadDetailResponse:
    """
    Get detailed information about a specific lead
    """
    pass
```

#### Update Lead Status
```python
@router.put("/leads/{lead_id}/status")
async def update_lead_status(
    lead_id: str,
    status_update: LeadStatusUpdate,
    current_user: User = Depends(get_current_active_user),
    db: Session = Depends(get_db)
) -> LeadUpdateResponse:
    """
    Update lead status and add notes
    """
    pass
```

#### Export Leads
```python
@router.get("/leads/export")
async def export_leads(
    format: str = "csv",
    date_from: Optional[date] = None,
    date_to: Optional[date] = None,
    current_user: User = Depends(get_current_active_user),
    db: Session = Depends(get_db)
) -> FileResponse:
    """
    Export leads data in various formats (CSV, Excel)
    """
    pass
```

### File Upload API (`/api/v1/files`)

#### Upload File
```python
@router.post("/upload/{session_id}")
async def upload_file(
    session_id: str,
    file: UploadFile = File(...),
    db: Session = Depends(get_db)
) -> FileUploadResponse:
    """
    Handle file uploads from chat widget
    
    Process:
    1. Validate file type, size, and content
    2. Generate secure signed URL for storage
    3. Process and optimize image if applicable
    4. Store file metadata in database
    5. Return public URL for widget display
    
    Rate limit: 10 uploads per minute per IP
    """
    pass
```

#### Get File
```python
@router.get("/files/{file_id}")
async def get_file(
    file_id: str,
    current_user: User = Depends(get_current_active_user),
    db: Session = Depends(get_db)
) -> FileResponse:
    """
    Retrieve uploaded file with proper authorization
    """
    pass
```

### Authentication API (`/api/v1/auth`)

#### Login
```python
@router.post("/auth/login")
async def login(
    credentials: UserCredentials,
    db: Session = Depends(get_db)
) -> AuthResponse:
    """
    Authenticate user and return JWT token
    """
    pass
```

#### Refresh Token
```python
@router.post("/auth/refresh")
async def refresh_token(
    refresh_token: str,
    db: Session = Depends(get_db)
) -> AuthResponse:
    """
    Refresh expired JWT token
    """
    pass
```

### Webhook API (`/api/v1/webhooks`)

#### Stripe Webhook
```python
@router.post("/webhooks/stripe")
async def stripe_webhook(
    request: Request,
    stripe_signature: str = Header(..., alias="stripe-signature"),
    db: Session = Depends(get_db)
):
    """
    Handle Stripe webhook events for subscription management
    """
    pass
```

#### External Integration Webhook
```python
@router.post("/webhooks/{company_id}/external")
async def external_webhook(
    company_id: str,
    payload: dict,
    authorization: str = Header(...),
    db: Session = Depends(get_db)
):
    """
    Receive webhooks from external services (CRM, marketing tools)
    """
    pass
```

## Request/Response Models

### Chat Models
```python
class ChatMessage(BaseModel):
    message: str
    session_id: str
    metadata: Optional[Dict[str, Any]] = {}

class ChatMessageResponse(BaseModel):
    message: str
    session_id: str
    bot_response: bool = True
    requires_input: bool = True
    conversation_complete: bool = False
    extracted_data: Optional[Dict[str, Any]] = {}
```

### Lead Models
```python
class LeadCreate(BaseModel):
    name: Optional[str]
    phone: Optional[str]
    email: Optional[str]
    service_type: Optional[str]
    urgency: Optional[str]
    description: Optional[str]

class LeadResponse(BaseModel):
    id: str
    company_id: str
    session_id: str
    status: str
    name: Optional[str]
    phone: Optional[str]
    email: Optional[str]
    service_type: Optional[str]
    urgency: Optional[str]
    created_at: datetime
    files: List[FileResponse] = []
```

### File Models
```python
class FileUploadResponse(BaseModel):
    file_id: str
    filename: str
    file_type: str
    file_size: int
    public_url: str
    upload_timestamp: datetime

class FileResponse(BaseModel):
    id: str
    filename: str
    file_type: str
    file_size: int
    public_url: str
    upload_timestamp: datetime
```

## Middleware & Dependencies

### Authentication Middleware
```python
# /backend/core/security.py

async def get_current_user(
    authorization: str = Header(None),
    db: Session = Depends(get_db)
) -> Optional[User]:
    """
    Extract and validate JWT token, return current user
    """
    if not authorization or not authorization.startswith("Bearer "):
        return None
    
    token = authorization.split(" ")[1]
    try:
        payload = jwt.decode(token, settings.JWT_SECRET, algorithms=["HS256"])
        user_id = payload.get("sub")
        if user_id:
            return db.query(User).filter(User.id == user_id).first()
    except jwt.JWTError:
        return None
    
    return None

async def get_current_active_user(
    current_user: User = Depends(get_current_user)
) -> User:
    """
    Require authenticated and active user
    """
    if not current_user:
        raise HTTPException(status_code=401, detail="Authentication required")
    if not current_user.is_active:
        raise HTTPException(status_code=403, detail="User account disabled")
    return current_user
```

### Rate Limiting Middleware
```python
# /backend/middleware/rate_limiting.py

from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

# Usage on endpoints
@router.post("/chat/{bot_id}/message")
@limiter.limit("60/minute")
async def send_message(request: Request, ...):
    pass
```

### Database Session Management
```python
# /backend/core/database.py

from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker

engine = create_async_engine(settings.DATABASE_URL)
AsyncSessionLocal = sessionmaker(engine, class_=AsyncSession)

async def get_db():
    """
    Dependency to get database session
    """
    async with AsyncSessionLocal() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
        finally:
            await session.close()
```

## Error Handling

### Custom Exception Classes
```python
# /backend/core/exceptions.py

class ClavardoException(Exception):
    """Base exception for Clavardo-specific errors"""
    pass

class ValidationError(ClavardoException):
    """Input validation failed"""
    pass

class AuthenticationError(ClavardoException):
    """Authentication failed"""
    pass

class AuthorizationError(ClavardoException):
    """Authorization failed"""
    pass

class AIProcessingError(ClavardoException):
    """AI processing failed"""
    pass

class ExternalServiceError(ClavardoException):
    """External service integration failed"""
    pass
```

### Global Exception Handler
```python
# /backend/main.py

@app.exception_handler(ClavardoException)
async def clavardo_exception_handler(request: Request, exc: ClavardoException):
    """
    Handle custom Clavardo exceptions
    """
    return JSONResponse(
        status_code=400,
        content={
            "error": exc.__class__.__name__,
            "message": str(exc),
            "timestamp": datetime.utcnow().isoformat()
        }
    )

@app.exception_handler(ValidationError)
async def validation_exception_handler(request: Request, exc: ValidationError):
    """
    Handle validation errors with detailed feedback
    """
    return JSONResponse(
        status_code=422,
        content={
            "error": "ValidationError",
            "message": str(exc),
            "timestamp": datetime.utcnow().isoformat()
        }
    )
```

## API Documentation

### OpenAPI Configuration
```python
# /backend/main.py

app = FastAPI(
    title="Clavardo API",
    description="AI-powered lead qualification chatbot API",
    version="1.0.0",
    openapi_url="/api/v1/openapi.json",
    docs_url="/api/docs",
    redoc_url="/api/redoc",
    contact={
        "name": "Clavardo Support",
        "email": "support@clavardo.com"
    },
    license_info={
        "name": "Proprietary"
    }
)
```

### Comprehensive Endpoint Documentation
```python
@router.post(
    "/chat/{bot_id}/message",
    response_model=ChatMessageResponse,
    summary="Process chat message",
    description="""
    Process a chat message through the AI conversation engine.
    
    This endpoint handles the core chat functionality:
    1. Validates the bot configuration and session
    2. Processes the message with the appropriate AI agent
    3. Extracts and stores lead data
    4. Triggers notifications if qualification criteria are met
    5. Returns the AI-generated response
    
    **Rate Limiting:** 60 requests per minute per IP address
    
    **Authentication:** No authentication required for chat functionality
    """,
    responses={
        200: {
            "description": "Message processed successfully",
            "content": {
                "application/json": {
                    "example": {
                        "message": "Thanks for your interest! Could you tell me your name?",
                        "session_id": "sess_abc123",
                        "requires_input": True,
                        "conversation_complete": False
                    }
                }
            }
        },
        400: {"description": "Invalid message format or bot configuration"},
        429: {"description": "Rate limit exceeded"},
        500: {"description": "Internal server error during AI processing"}
    },
    tags=["Chat"]
)
async def send_message(...):
    pass
```

## WebSocket Implementation (Future)

### Real-time Chat Support
```python
# /backend/api/v1/websocket.py

@app.websocket("/ws/{bot_id}/{session_id}")
async def websocket_endpoint(
    websocket: WebSocket,
    bot_id: str,
    session_id: str,
    db: Session = Depends(get_db)
):
    """
    WebSocket endpoint for real-time chat communication
    
    Features:
    - Real-time message exchange
    - Typing indicators
    - Connection status updates
    - Automatic reconnection handling
    """
    await websocket.accept()
    
    try:
        while True:
            # Receive message from client
            data = await websocket.receive_text()
            message_data = json.loads(data)
            
            # Process message through AI engine
            ai_response = await process_chat_message(
                message_data, bot_id, session_id, db
            )
            
            # Send response back to client
            await websocket.send_text(json.dumps({
                "type": "message",
                "data": ai_response
            }))
            
    except WebSocketDisconnect:
        # Handle client disconnection
        await cleanup_websocket_session(session_id)
```

## API Testing & Documentation

### Automated API Testing
```python
# /tests/api/test_chat_endpoints.py

class TestChatAPI:
    """
    Integration tests for chat API endpoints
    """
    
    @pytest.mark.asyncio
    async def test_send_message_success(self, client, test_bot):
        """
        Test successful message processing
        """
        response = await client.post(
            f"/api/v1/chat/{test_bot.id}/message",
            json={
                "message": "Hi, I need roof repair",
                "session_id": "test_session_123"
            }
        )
        
        assert response.status_code == 200
        data = response.json()
        assert "message" in data
        assert data["session_id"] == "test_session_123"
        assert data["bot_response"] is True
    
    @pytest.mark.asyncio
    async def test_rate_limiting(self, client, test_bot):
        """
        Test rate limiting enforcement
        """
        # Send messages rapidly to trigger rate limit
        for i in range(65):  # Exceed 60/minute limit
            response = await client.post(
                f"/api/v1/chat/{test_bot.id}/message",
                json={
                    "message": f"Test message {i}",
                    "session_id": "rate_limit_test"
                }
            )
        
        # Last request should be rate limited
        assert response.status_code == 429
```

### API Performance Monitoring
```python
# /backend/middleware/monitoring.py

class APIPerformanceMiddleware:
    """
    Monitor API performance and log metrics
    """
    
    def __init__(self, app):
        self.app = app
    
    async def __call__(self, scope, receive, send):
        if scope["type"] == "http":
            start_time = time.time()
            
            # Process request
            await self.app(scope, receive, send)
            
            # Log performance metrics
            duration = time.time() - start_time
            endpoint = scope["path"]
            method = scope["method"]
            
            # Record metrics
            API_REQUEST_DURATION.labels(
                method=method,
                endpoint=endpoint
            ).observe(duration)
            
            # Log slow requests
            if duration > 2.0:  # Log requests taking more than 2 seconds
                logger.warning(
                    "Slow API request",
                    endpoint=endpoint,
                    method=method,
                    duration=duration
                )
```

## Security Implementation

### Input Validation & Sanitization
```python
# /backend/utils/validation.py

class APIValidator:
    """
    Comprehensive input validation for API endpoints
    """
    
    @staticmethod
    def validate_chat_message(message: str) -> str:
        """
        Validate and sanitize chat message input
        """
        if not message or not message.strip():
            raise ValidationError("Message cannot be empty")
        
        if len(message) > 2000:
            raise ValidationError("Message too long (max 2000 characters)")
        
        # Sanitize HTML and potentially harmful content
        sanitized = html.escape(message.strip())
        
        # Remove excessive whitespace
        sanitized = re.sub(r'\s+', ' ', sanitized)
        
        return sanitized
    
    @staticmethod
    def validate_session_id(session_id: str) -> str:
        """
        Validate session ID format
        """
        if not session_id or len(session_id) < 8:
            raise ValidationError("Invalid session ID")
        
        # Ensure session ID contains only safe characters
        if not re.match(r'^[a-zA-Z0-9_-]+, session_id):
            raise ValidationError("Session ID contains invalid characters")
        
        return session_id
    
    @staticmethod
    def validate_file_upload(file: UploadFile) -> bool:
        """
        Validate uploaded file
        """
        allowed_types = {
            'image/jpeg', 'image/png', 'image/webp', 'image/heic'
        }
        max_size = 10 * 1024 * 1024  # 10MB
        
        if file.content_type not in allowed_types:
            raise ValidationError(f"Unsupported file type: {file.content_type}")
        
        if file.size > max_size:
            raise ValidationError("File too large (max 10MB)")
        
        if not file.filename or '..' in file.filename:
            raise ValidationError("Invalid filename")
        
        return True
```

### API Security Headers
```python
# /backend/middleware/security.py

from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware

# CORS configuration
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.ALLOWED_ORIGINS,
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["*"],
    expose_headers=["X-Rate-Limit-Remaining", "X-Rate-Limit-Reset"]
)

# Trusted host middleware
app.add_middleware(
    TrustedHostMiddleware,
    allowed_hosts=settings.ALLOWED_HOSTS
)

# Security headers middleware
@app.middleware("http")
async def add_security_headers(request: Request, call_next):
    """
    Add security headers to all responses
    """
    response = await call_next(request)
    
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["X-XSS-Protection"] = "1; mode=block"
    response.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
    response.headers["Content-Security-Policy"] = "default-src 'self'"
    
    return response
```

## API Versioning Strategy

### Version Management
```python
# /backend/api/v1/__init__.py

from fastapi import APIRouter

# V1 API router with version prefix
v1_router = APIRouter(prefix="/api/v1")

# Include all endpoint routers
v1_router.include_router(chat.router, prefix="/chat", tags=["chat"])
v1_router.include_router(leads.router, prefix="/leads", tags=["leads"])
v1_router.include_router(auth.router, prefix="/auth", tags=["authentication"])
v1_router.include_router(files.router, prefix="/files", tags=["files"])
v1_router.include_router(webhooks.router, prefix="/webhooks", tags=["webhooks"])
```

### Backward Compatibility
```python
# Future V2 implementation approach
# /backend/api/v2/__init__.py

from fastapi import APIRouter

v2_router = APIRouter(prefix="/api/v2")

# V2 endpoints can coexist with V1
# Gradual migration strategy with deprecation notices
```

## Logging & Monitoring

### Structured Logging
```python
# /backend/core/logging.py

import structlog

# Configure structured logging
structlog.configure(
    processors=[
        structlog.stdlib.filter_by_level,
        structlog.stdlib.add_logger_name,
        structlog.stdlib.add_log_level,
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.JSONRenderer()
    ],
    context_class=dict,
    logger_factory=structlog.stdlib.LoggerFactory(),
    cache_logger_on_first_use=True,
)

logger = structlog.get_logger()

# Usage in API endpoints
@router.post("/chat/{bot_id}/message")
async def send_message(...):
    logger.info(
        "Processing chat message",
        bot_id=bot_id,
        session_id=session_id,
        message_length=len(message.message)
    )
```

### Health Check Endpoints
```python
# /backend/api/v1/health.py

@router.get("/health")
async def health_check():
    """
    Basic health check for load balancers
    """
    return {"status": "healthy", "timestamp": datetime.utcnow()}

@router.get("/health/detailed")
async def detailed_health_check(db: Session = Depends(get_db)):
    """
    Detailed health check including service dependencies
    """
    checks = {}
    overall_status = "healthy"
    
    # Database check
    try:
        await db.execute("SELECT 1")
        checks["database"] = "ok"
    except Exception as e:
        checks["database"] = f"error: {str(e)}"
        overall_status = "unhealthy"
    
    # AI services check
    try:
        # Quick AI service ping
        ai_status = await check_ai_services()
        checks["ai_services"] = "ok" if ai_status else "degraded"
    except Exception as e:
        checks["ai_services"] = f"error: {str(e)}"
        overall_status = "degraded"
    
    # External services check
    try:
        external_status = await check_external_services()
        checks["external_services"] = "ok" if external_status else "degraded"
    except Exception as e:
        checks["external_services"] = f"error: {str(e)}"
    
    return {
        "status": overall_status,
        "timestamp": datetime.utcnow(),
        "checks": checks,
        "version": "1.0.0"
    }
```

This completes the API Architecture documentation, covering the FastAPI backend structure, endpoint definitions, middleware, security, and monitoring aspects that Guilherme will primarily work on, while clearly indicating integration points with Roman's AI components.