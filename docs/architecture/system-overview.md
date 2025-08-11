# System Architecture Overview

## High-Level Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client Web    │    │     Admin       │    │   Mobile App    │
│     Sites       │    │   Dashboard     │    │   (Future)      │
└─────┬───────────┘    └─────┬───────────┘    └─────────────────┘
      │                      │
      ├──────────────────────┼─────────────────────┐
      │                      │                     │
┌─────▼───────────┐    ┌─────▼───────────┐    ┌────▼──────────┐
│   Chat Widget   │    │  Next.js Admin  │    │   Auth        │
│  (Vanilla JS)   │    │    Dashboard    │    │ (Supabase)    │
└─────┬───────────┘    └─────┬───────────┘    └───────────────┘
      │                      │
      └──────────────────────|
                             │                     
                      ┌──────▼──────────┐    ┌────-──────────┐
                      │   FastAPI       │    │   Database    │
                      │   Backend       │───>│ (PostgreSQL)  │
                      └─────┬───────────┘    └───────────────┘
                            │
           ┌────────────────┼────────────────┐
           │                │                │
    ┌──────▼──────┐  ┌──────▼──────┐  ┌──────▼──────┐
    │ AI Engine   │  │ Notification│  │ File Storage│
    │ (Multi-LLM) │  │   System    │  │ (Supabase)  │
    └─────────────┘  └─────────────┘  └─────────────┘
```

## Component Interaction Flow

1. **User visits client website** → Chat widget loads
2. **User starts conversation** → Widget sends message to FastAPI backend
3. **Backend processes message** → AI engine determines response and extracts data
4. **Lead qualification completes** → System triggers notifications
5. **Business owner receives alerts** → Can view lead details in admin dashboard

## Technology Stack

### Frontend Technologies
| Component | Technology | Purpose |
|-----------|------------|---------|
| Admin Dashboard | Next.js 14 (App Router) | Multi-tenant admin interface |
| UI Framework | Tailwind CSS + shadcn/ui | Consistent, responsive design |
| Chat Widget | Vanilla JavaScript | Lightweight, universal compatibility |
| Widget Architecture | Web Components + Shadow DOM | Style isolation and encapsulation |

### Backend Technologies
| Component | Technology | Purpose |
|-----------|------------|---------|
| API Server | FastAPI (Python) | High-performance async API |
| Database | PostgreSQL (Supabase) | Relational data with real-time features |
| Authentication | Supabase Auth | JWT-based multi-tenant auth |
| File Storage | Supabase Storage | Secure file uploads with signed URLs |

### AI/ML Stack
| Component | Technology | Purpose |
|-----------|------------|---------|
| Primary LLM | OpenAI GPT-4 | Conversational AI and reasoning |
| Fallback LLM | Anthropic Claude | Backup for reliability |
| Specialized Tasks | Perplexity API | Research and fact-checking |
| Orchestration | Custom Python | Multi-agent coordination |

### External Services
| Service | Purpose | Integration Method |
|---------|---------|-------------------|
| Twilio | SMS notifications | REST API |
| Resend | Email notifications | REST API |
| Stripe | Subscription billing | Webhooks + API |
| Zapier/Make | Workflow automation | Webhooks |
| Cloudinary | Image processing (optional) | REST API |

### Development & Deployment
| Tool | Purpose |
|------|---------|
| GitHub | Version control and CI/CD |
| Vercel | Frontend hosting |
| Supabase Edge Functions | Serverless backend |
| Cursor | AI-assisted development |
| Postman | API testing |
| Loom | Team communication |

## Core System Features

### Multi-Tenant Architecture
- **Company Isolation**: Each company has isolated data and settings
- **User Management**: Role-based access control (admin, viewer)
- **Bot Configuration**: Industry-specific conversation flows
- **Billing Integration**: Subscription management via Stripe

### Real-Time Communication
- **WebSocket Support**: Real-time chat functionality
- **Session Management**: Persistent conversation state
- **File Uploads**: Image and document handling
- **Notification System**: Multi-channel alerts

### AI-Powered Qualification
- **Multi-Agent System**: Specialized agents for different tasks
- **Lead Extraction**: Automatic data capture from conversations
- **Intent Recognition**: Understanding user needs and urgency
- **Conversation Flow**: Dynamic routing based on context

### Security & Compliance
- **Row-Level Security**: Database-level tenant isolation
- **JWT Authentication**: Secure API access
- **Input Validation**: Comprehensive data sanitization
- **GDPR Compliance**: Data privacy and deletion capabilities

## Data Flow Architecture

### Chat Message Processing
1. User sends message via widget
2. Widget forwards to FastAPI backend
3. Backend validates and authenticates request
4. AI engine processes message and generates response
5. Extracted data updates lead information
6. Response sent back to widget
7. Notifications triggered if criteria met

### Lead Management Flow
1. Conversation begins with anonymous session
2. AI extracts contact information progressively
3. Lead record created when minimum data available
4. Qualification score calculated continuously
5. Notifications sent when thresholds reached
6. Admin dashboard updated in real-time

### File Upload Flow
1. User uploads file via widget
2. Client-side validation and compression
3. Secure upload URL generated
4. File stored in Supabase Storage
5. Metadata saved to database
6. Public URL generated for access
7. AI analysis queued (future feature)

## Scalability Considerations

### Horizontal Scaling
- **Stateless API**: Enables multiple backend instances
- **Database Clustering**: PostgreSQL read replicas
- **CDN Distribution**: Global widget and asset delivery
- **Microservices Ready**: Modular architecture for splitting

### Performance Optimization
- **Caching Strategy**: Redis for session and prompt caching
- **API Rate Limiting**: Per-tenant and global limits
- **Database Indexing**: Optimized queries for lead retrieval
- **Async Processing**: Non-blocking I/O for external services

### Monitoring & Observability
- **Application Metrics**: Performance and usage tracking
- **Error Tracking**: Comprehensive error logging and alerting
- **Health Checks**: Automated system status monitoring
- **Analytics**: User behavior and conversion tracking

## Security Architecture

### Authentication & Authorization
- **JWT Tokens**: Stateless authentication
- **Role-Based Access**: Granular permission system
- **Multi-Factor Auth**: Enhanced security for admin accounts
- **Session Management**: Secure token handling

### Data Protection
- **Encryption**: Data at rest and in transit
- **Input Sanitization**: XSS and injection prevention
- **File Validation**: Malware and content scanning
- **Audit Logging**: Complete activity tracking

### Network Security
- **HTTPS Only**: Encrypted communication
- **CORS Configuration**: Restricted cross-origin access
- **Rate Limiting**: DDoS and abuse prevention
- **IP Allowlisting**: Admin access restrictions

## Integration Points

### External Service APIs
- **AI Providers**: OpenAI, Anthropic, Perplexity
- **Communication**: Twilio (SMS), Resend (Email)
- **Payments**: Stripe subscription management
- **Analytics**: Customer behavior tracking

### Webhook Integrations
- **CRM Systems**: Salesforce, HubSpot, Pipedrive
- **Marketing Tools**: Mailchimp, ConvertKit
- **Automation**: Zapier, Make workflows
- **Custom Integrations**: Client-specific endpoints

## Development Architecture

### Development Workflow
- **Feature Branches**: Isolated development and testing
- **Code Reviews**: Mandatory peer review process
- **Automated Testing**: Unit, integration, and E2E tests
- **Continuous Integration**: Automated builds and deployments

### Documentation Strategy
- **Architecture Decision Records**: Design decision tracking
- **API Documentation**: Automated OpenAPI specification
- **Code Comments**: Inline documentation for complex logic
- **Team Knowledge**: Shared understanding and onboarding guides