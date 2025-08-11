# Database Schema Design

## Overview

Clavardo uses PostgreSQL as the primary database, hosted on Supabase for real-time capabilities and built-in authentication. The schema is designed for multi-tenancy with Row Level Security (RLS) for data isolation.

## Core Tables Structure

### Companies Table
Stores information about service businesses using the platform.

```sql
CREATE TABLE companies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    industry VARCHAR(100) NOT NULL DEFAULT 'roofing',
    phone VARCHAR(20),
    email VARCHAR(255),
    website VARCHAR(255),
    timezone VARCHAR(50) DEFAULT 'America/New_York',
    settings JSONB DEFAULT '{}',
    stripe_customer_id VARCHAR(255),
    subscription_status VARCHAR(50) DEFAULT 'trial',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_companies_industry ON companies(industry);
CREATE INDEX idx_companies_subscription_status ON companies(subscription_status);
CREATE INDEX idx_companies_stripe_customer_id ON companies(stripe_customer_id);
```

### Users Table
Manages company users with role-based access control.

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id UUID REFERENCES companies(id) ON DELETE CASCADE,
    email VARCHAR(255) UNIQUE NOT NULL,
    role VARCHAR(50) NOT NULL DEFAULT 'viewer',
    name VARCHAR(255),
    phone VARCHAR(20),
    is_active BOOLEAN DEFAULT true,
    last_login TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_users_company_id ON users(company_id);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
```

### Bots Table
Configuration for AI chatbots per company.

```sql
CREATE TABLE bots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id UUID REFERENCES companies(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    industry VARCHAR(100) NOT NULL,
    prompt_template JSONB NOT NULL,
    is_active BOOLEAN DEFAULT true,
    widget_settings JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_bots_company_id ON bots(company_id);
CREATE INDEX idx_bots_industry ON bots(industry);
CREATE INDEX idx_bots_is_active ON bots(is_active);
```

### Leads Table
Central table storing qualified leads from conversations.

```sql
CREATE TABLE leads (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    company_id UUID REFERENCES companies(id) ON DELETE CASCADE,
    bot_id UUID REFERENCES bots(id) ON DELETE SET NULL,
    session_id VARCHAR(255) NOT NULL,
    status VARCHAR(50) DEFAULT 'new',
    source_url VARCHAR(500),
    utm_data JSONB DEFAULT '{}',
    
    -- Contact Information
    name VARCHAR(255),
    phone VARCHAR(20),
    email VARCHAR(255),
    
    -- Service Details
    service_type VARCHAR(100),
    urgency VARCHAR(50),
    description TEXT,
    property_address TEXT,
    property_type VARCHAR(100),
    
    -- Scheduling
    preferred_contact_time VARCHAR(100),
    availability_notes TEXT,
    
    -- System Fields
    conversation_transcript JSONB DEFAULT '[]',
    extracted_data JSONB DEFAULT '{}',
    assigned_to UUID REFERENCES users(id) ON DELETE SET NULL,
    notes TEXT,
    
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes for performance and queries
CREATE INDEX idx_leads_company_id ON leads(company_id);
CREATE INDEX idx_leads_session_id ON leads(session_id);
CREATE INDEX idx_leads_status ON leads(status);
CREATE INDEX idx_leads_phone ON leads(phone);
CREATE INDEX idx_leads_email ON leads(email);
CREATE INDEX idx_leads_assigned_to ON leads(assigned_to);
CREATE INDEX idx_leads_created_at ON leads(created_at DESC);
CREATE INDEX idx_leads_urgency ON leads(urgency);
```

### Lead Files Table
Manages file uploads associated with leads.

```sql
CREATE TABLE lead_files (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    lead_id UUID REFERENCES leads(id) ON DELETE CASCADE,
    filename VARCHAR(255) NOT NULL,
    file_type VARCHAR(100) NOT NULL,
    file_size INTEGER NOT NULL,
    storage_path VARCHAR(500) NOT NULL,
    public_url VARCHAR(500),
    upload_timestamp TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_lead_files_lead_id ON lead_files(lead_id);
CREATE INDEX idx_lead_files_file_type ON lead_files(file_type);
```

### Conversations Table
Stores complete conversation history for analysis and debugging.

```sql
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    lead_id UUID REFERENCES leads(id) ON DELETE CASCADE,
    session_id VARCHAR(255) NOT NULL,
    message_type VARCHAR(20) NOT NULL, -- 'user', 'bot', 'system'
    content TEXT NOT NULL,
    metadata JSONB DEFAULT '{}',
    timestamp TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_conversations_lead_id ON conversations(lead_id);
CREATE INDEX idx_conversations_session_id ON conversations(session_id);
CREATE INDEX idx_conversations_timestamp ON conversations(timestamp DESC);
CREATE INDEX idx_conversations_message_type ON conversations(message_type);
```

## Row Level Security (RLS)

### Enable RLS on All Tables
```sql
-- Enable RLS on all tables
ALTER TABLE companies ENABLE ROW LEVEL SECURITY;
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE bots ENABLE ROW LEVEL SECURITY;
ALTER TABLE leads ENABLE ROW LEVEL SECURITY;
ALTER TABLE lead_files ENABLE ROW LEVEL SECURITY;
ALTER TABLE conversations ENABLE ROW LEVEL SECURITY;
```

### Companies RLS Policies
```sql
-- Users can only access their own company
CREATE POLICY "Users can only access their own company" ON companies
    FOR ALL USING (
        id IN (
            SELECT company_id FROM users 
            WHERE users.id = auth.uid()
        )
    );
```

### Users RLS Policies
```sql
-- Company users can view other users in their company
CREATE POLICY "Company users access" ON users
    FOR SELECT USING (
        company_id IN (
            SELECT company_id FROM users 
            WHERE users.id = auth.uid()
        )
    );

-- Only admin users can manage company users
CREATE POLICY "Admin users can manage company users" ON users
    FOR INSERT, UPDATE, DELETE USING (
        company_id IN (
            SELECT company_id FROM users 
            WHERE users.id = auth.uid() AND users.role = 'admin'
        )
    );
```

### Leads RLS Policies
```sql
-- Company users can access leads from their company
CREATE POLICY "Company leads access" ON leads
    FOR SELECT USING (
        company_id IN (
            SELECT company_id FROM users 
            WHERE users.id = auth.uid()
        )
    );

-- Lead updates by assigned users or admins
CREATE POLICY "Lead updates by assigned users" ON leads
    FOR UPDATE USING (
        assigned_to = auth.uid() OR
        company_id IN (
            SELECT company_id FROM users 
            WHERE users.id = auth.uid() AND users.role = 'admin'
        )
    );

-- Lead creation by company users
CREATE POLICY "Lead creation by company users" ON leads
    FOR INSERT WITH CHECK (
        company_id IN (
            SELECT company_id FROM users 
            WHERE users.id = auth.uid()
        )
    );
```

### Bots RLS Policies
```sql
-- Company users can access their company's bots
CREATE POLICY "Company bots access" ON bots
    FOR ALL USING (
        company_id IN (
            SELECT company_id FROM users 
            WHERE users.id = auth.uid()
        )
    );
```

### Lead Files RLS Policies
```sql
-- Users can access files for leads from their company
CREATE POLICY "Company lead files access" ON lead_files
    FOR ALL USING (
        lead_id IN (
            SELECT id FROM leads 
            WHERE company_id IN (
                SELECT company_id FROM users 
                WHERE users.id = auth.uid()
            )
        )
    );
```

### Conversations RLS Policies
```sql
-- Users can access conversations for leads from their company
CREATE POLICY "Company conversations access" ON conversations
    FOR ALL USING (
        lead_id IN (
            SELECT id FROM leads 
            WHERE company_id IN (
                SELECT company_id FROM users 
                WHERE users.id = auth.uid()
            )
        )
    );
```

## Data Types and Enums

### Lead Status Enum
```sql
CREATE TYPE lead_status AS ENUM (
    'new',
    'qualified',
    'contacted',
    'scheduled',
    'completed',
    'lost'
);
```

### Urgency Levels
```sql
CREATE TYPE urgency_level AS ENUM (
    'low',
    'standard',
    'high',
    'emergency'
);
```

### User Roles
```sql
CREATE TYPE user_role AS ENUM (
    'admin',
    'manager',
    'viewer'
);
```

## Triggers and Functions

### Update Timestamp Trigger
```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

-- Apply to all tables with updated_at column
CREATE TRIGGER update_companies_updated_at 
    BEFORE UPDATE ON companies 
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_users_updated_at 
    BEFORE UPDATE ON users 
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_bots_updated_at 
    BEFORE UPDATE ON bots 
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_leads_updated_at 
    BEFORE UPDATE ON leads 
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

### Lead Notification Trigger
```sql
CREATE OR REPLACE FUNCTION notify_lead_update()
RETURNS TRIGGER AS $$
BEGIN
    -- Notify when lead status changes to qualified
    IF NEW.status = 'qualified' AND OLD.status != 'qualified' THEN
        PERFORM pg_notify(
            'lead_qualified',
            json_build_object(
                'lead_id', NEW.id,
                'company_id', NEW.company_id,
                'urgency', NEW.urgency
            )::text
        );
    END IF;
    
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER lead_status_change_notification 
    AFTER UPDATE ON leads 
    FOR EACH ROW EXECUTE FUNCTION notify_lead_update();
```

## Database Migrations

### Alembic Configuration
The project uses Alembic for database migrations:

```python
# alembic/env.py
from sqlalchemy import engine_from_config, pool
from alembic import context
from backend.models import Base

# Import all models to ensure they're registered
from backend.models.company import Company
from backend.models.user import User
from backend.models.bot import Bot
from backend.models.lead import Lead
from backend.models.conversation import Conversation

target_metadata = Base.metadata
```

### Sample Migration
```python
"""Create initial tables

Revision ID: 001_initial_tables
Revises: 
Create Date: 2024-01-01 10:00:00.000000

"""
from alembic import op
import sqlalchemy as sa
from sqlalchemy.dialects import postgresql

# revision identifiers
revision = '001_initial_tables'
down_revision = None
branch_labels = None
depends_on = None

def upgrade():
    # Create companies table
    op.create_table('companies',
        sa.Column('id', postgresql.UUID(), nullable=False),
        sa.Column('name', sa.String(255), nullable=False),
        sa.Column('industry', sa.String(100), nullable=False),
        sa.Column('created_at', sa.TIMESTAMP(timezone=True), nullable=False),
        sa.PrimaryKeyConstraint('id')
    )
    
    # Create other tables...

def downgrade():
    op.drop_table('companies')
    # Drop other tables...
```

## Performance Considerations

### Indexing Strategy
- **Primary Keys**: All tables use UUIDs for global uniqueness
- **Foreign Keys**: Indexed for join performance
- **Search Fields**: Phone, email, session_id indexed
- **Time-based Queries**: Created_at indexed for chronological sorting

### Query Optimization
- **Composite Indexes**: For multi-column queries
- **Partial Indexes**: For filtered queries (e.g., active bots only)
- **JSONB Indexes**: For settings and metadata queries

### Data Archival
- **Conversation Archival**: Move old conversations to archive tables
- **Lead Retention**: Configurable data retention policies
- **File Cleanup**: Automated cleanup of unused uploaded files

## Backup and Recovery

### Backup Strategy
- **Daily Automated Backups**: Full database backup via Supabase
- **Point-in-Time Recovery**: Available for critical data restoration
- **Export Functionality**: Manual data export for compliance

### Data Recovery
- **Soft Deletes**: Important records marked as deleted rather than removed
- **Audit Trail**: Complete change history for critical tables
- **Restoration Process**: Documented procedures for data recovery

## Security Considerations

### Data Encryption
- **At Rest**: Database encryption via Supabase
- **In Transit**: TLS for all connections
- **Sensitive Fields**: Additional encryption for PII if required

### Access Control
- **Row Level Security**: Tenant isolation at database level
- **Connection Limits**: Restricted database connections
- **Audit Logging**: All data access logged and monitored