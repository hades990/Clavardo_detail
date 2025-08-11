# Clavardo — Conversion-Focused Feature Specification

## 🎯 Core Mission
**Turn website visitors into booked appointments through psychology-driven chat conversations that we control and continuously optimize.**

---

## Platform Architecture

### **Client Controls** (What they configure)
- Business facts and capabilities
- Service offerings and pricing ranges
- Availability and capacity
- Licenses and certifications
- Service areas and territories
- Team information

### **Clavardo Controls** (Our secret sauce)
- All conversion copy and messaging
- Psychological triggers and timing
- Objection handling scripts
- Urgency and scarcity language
- A/B testing and optimization
- Behavioral response patterns

---

## Conversion Engine Components

### **The Visitor Intelligence System**
Classifies visitors in real-time and applies appropriate conversion strategy:

#### **Visitor Types & Conversion Strategies**
1. **Emergency Visitors** (>80% conversion target)
   - Detection: Keywords, time of day, page visited
   - Strategy: Skip pleasantries, immediate availability check
   - Copy style: Direct, authoritative, solution-focused
   - Goal: Phone number in <60 seconds

2. **Price Shoppers** (40-50% conversion target)
   - Detection: Time on pricing page, comparison language
   - Strategy: Value stacking before price reveal
   - Copy style: Educational, value-focused
   - Goal: Capture contact before giving range

3. **Researchers** (25-35% conversion target)
   - Detection: Multiple page visits, slow responses
   - Strategy: Build authority, soft education
   - Copy style: Helpful, non-pushy, expert
   - Goal: Email for follow-up sequence

4. **Ready Buyers** (>70% conversion target)
   - Detection: "Book", "schedule", "available" keywords
   - Strategy: Reduce friction, fast-track to calendar
   - Copy style: Assumptive, confident
   - Goal: Appointment booked immediately

### **The Conversion Script Library**
Pre-written, tested, optimized messages organized by:

#### **Opening Hooks** (A/B tested continuously)
- The Urgency Hook: "🚨 Emergency repair needed? Get help in 2 minutes"
- The Availability Hook: "✅ Checking availability? 2 crews in [city] today"
- The Authority Hook: "Licensed [trade] here - what's going on?"
- The Social Proof Hook: "Join 247 neighbors we helped this month"
- The Price Anxiety Hook: "Looking for a fair quote? 30 seconds to pricing"

#### **Objection Handlers** (Triggered automatically)
- "Need to think about it" → Soft hold with time limit
- "Too expensive" → Payment options + value reminder
- "Need spouse approval" → Send quote for sharing
- "Just looking for prices" → Capture before revealing
- "Had bad experience before" → Guarantee + references

#### **Psychological Triggers**
- Scarcity: "Only 2 slots left today"
- Urgency: "Prices increase Monday due to materials"
- Social Proof: "3 jobs on your street this week"
- Authority: "I see the issue - common in [neighborhood]"
- Loss Aversion: "This gets 3x more expensive if ignored"

---

## Plan Tiers & Conversion Features

### **Starter Plan - Core Conversion**
- 1 chatbot / 2,000 credits monthly
- Basic visitor intelligence (2 types)
- 5 opening hook templates
- Standard objection handlers
- Basic urgency/scarcity scripts
- Conversion dashboard
- Google Ads integration
- Mobile optimization

### **Pro Plan - Advanced Conversion**
- 3 chatbots / 3,000 credits monthly
- Full visitor intelligence (4 types)
- 15+ opening hook variations
- Advanced objection handling
- Dynamic urgency based on actual capacity
- Territory-based messaging
- Calendar integration for real availability
- Exit intent recovery
- A/B testing dashboard
- Competitor mention detection

### **Growth Plan - Conversion Mastery**
- 10 chatbots / 5,000 credits monthly
- AI-powered visitor prediction
- Unlimited script variations
- Multi-variant testing (3+ versions)
- Behavioral trigger sequences
- Advanced scoring algorithms
- Custom conversion funnels
- White-label options
- API access for custom integrations

### **Enterprise - Full Control**
- Unlimited chatbots / custom credits
- Custom script development
- Dedicated conversion optimization team
- Weekly performance reviews
- Custom AI training on their data
- Phone + chat integration
- Multi-language support

---

## Data Collection Strategy

### **Automated Website Scraping** (MVP)
Extracts facts without requiring manual input:
- Business name, phone, email
- Service areas from content
- Services offered
- Hours of operation
- Team member names
- License numbers if displayed
- Reviews/testimonials
- Pricing if shown
- Emergency service availability

### **Smart Data Requests**
Only ask for what we can't scrape:
- Actual daily capacity
- True emergency availability
- Minimum job values
- Service radius limits
- Preferred appointment duration
- Team specializations

### **Progressive Data Enhancement**
Start with minimum viable data, improve over time:
1. Day 1: Just company name + website URL
2. Week 1: Add capacity + availability
3. Week 2: Add team details
4. Week 3: Add competitive advantages
5. Monthly: Update seasonal changes

---

## The Conversion Technology Stack

### **Frontend Chat Widget**
- **Load Performance**: <50ms impact on page load
- **Behavioral Triggers**: 
  - Time-based (3, 10, 30 seconds)
  - Scroll-based (25%, 50%, bottom)
  - Exit intent detection
  - Return visitor recognition
  - Page-specific messaging
- **Mobile Optimization**:
  - Thumb-friendly positioning
  - Voice input option
  - Tap-to-text fallback
  - Auto-fill detection

### **Backend Intelligence Engine**

#### **Message Orchestration**
```
Visitor Input → Intent Classification → Script Selection → Response Generation → Delivery
                        ↓                      ↓                  ↓
                 [Track Response]    [Track Engagement]   [Track Conversion]
                        ↓                      ↓                  ↓
                 [Feed to A/B Test]  [Optimize Scripts]  [Update Strategies]
```

#### **Cost-Optimized AI Routing**
Based on our analysis, the optimal AI stack for Clavardo will use Gemini 1.5 Flash as the primary classification and initial response model, handling intent detection, urgency assessment, basic information extraction, and simple conversational replies. This provides blazing-fast sub-second responses at minimal cost while maintaining high intelligence. When conversations require advanced sales psychology - such as handling objections, building trust, addressing concerns, or closing appointments - we escalate to Claude Sonnet 4, which excels at emotional intelligence, natural rapport building, and conversion optimization. As a fallback mechanism for when either primary service is unavailable, we'll use GPT-4o-mini for basic operations or GPT-4 Turbo for complex scenarios, ensuring 100% uptime and reliability. This tiered approach delivers optimal conversion rates while maintaining cost efficiency, with most conversations handled by Gemini Flash and only escalating to Claude Sonnet when advanced psychological persuasion is needed to close the lead.

### **A/B Testing Engine**
- Test multiple script variations simultaneously
- Automatic winner declaration at statistical significance
- Gradual rollout of winning variations
- Segment tests by traffic source, time, device
- Track micro-conversions at each step

### **Analytics & Reporting**

#### **Conversion Metrics** (Real-time)
- Visitor → Engagement Rate
- Engagement → Contact Rate  
- Contact → Booking Rate
- Source-specific conversion rates
- Script performance scores
- Objection occurrence rates

#### **Business Metrics** (Daily)
- Leads generated
- Appointments booked
- Revenue attributed
- Cost per conversion
- ROI by traffic source

---

## Conversion-Focused Admin Interface

### **Dashboard 2.0 - The Conversion Command Center**
Primary view shows:
- Live visitors on site with intent scores
- Active conversations with conversion probability
- Real-time conversion funnel
- Script performance meters
- A/B test results
- Competitor alert feed

### **Business Profile Setup** (Simplified)
Just the facts we need:
1. Company basics (scraped + confirmed)
2. Service capabilities checklist
3. Actual availability settings
4. Territory definitions
5. Team member names/roles

No copy writing, no message crafting - we handle that.

### **Performance Insights**
- Which scripts convert best
- When visitors are most likely to convert
- What objections kill conversions
- Which pages generate most leads
- Optimal response timing data

---

## Integration Requirements

### **Marketing Platforms** (MVP)
- Google Ads: Conversion tracking, audience building
- Google Analytics: Enhanced ecommerce, goals
- Facebook Pixel: Custom conversions, CAPI
- Google Tag Manager: Event pushing

### **Business Tools** (Pro+)
- Calendars: Real availability for urgency
- CRM: Lead pushing, pipeline tracking
- Payment: Deposit collection in-chat
- SMS: Instant lead notifications

---

## Security & Trust Features

### **Privacy-First Design**
- No PII until visitor volunteers it
- GDPR/CCPA compliant widget
- Encrypted transmission
- Auto-data purging options

### **Brand Trust Builders**
- Subtle "Secured by Clavardo" badge
- SSL indicator in chat
- Business verification badges
- License display when configured

---

## **6-Week MVP Technical Roadmap (2 developers)**

### **Weeks 1-2: Core Infrastructure & Chat Engine**

#### **Backend (Developer 1)**
- **FastAPI** setup with core endpoints (`/chat/{bot_id}/message`, `/chat/{bot_id}/initialize`)
- **Supabase/PostgreSQL** schema: companies, users, bots, leads, conversations tables
- **SQLAlchemy** models + **Alembic** migrations
- **Puppeteer** scraping service for website data extraction
- **Socket.io** WebSocket server for real-time chat
- **Redis** for session management
- Basic message routing (visitor input → script selection → response)

#### **Frontend (Developer 2)**
- **Vanilla JS** widget with **Shadow DOM** (<100kb bundle)
- WebSocket connection to backend via **Socket.io** client
- **Next.js 14** admin app setup with **Tailwind CSS**
- **Supabase Auth** integration for login/signup
- Basic dashboard with lead list table

### **Weeks 3-4: Conversion Features & Integrations**

#### **Backend (Developer 1)**
- Pre-written conversion scripts (20 templates) stored in database
- Visitor classification service (Emergency/Price/Research/Ready detection)
- **Google Ads API** integration via Measurement Protocol
- **Resend/SendGrid** email notifications
- **Redis** rate limiting with **slowapi**
- **JWT** middleware for protected endpoints

#### **Frontend (Developer 2)**
- 3-step setup wizard in **Next.js** (URL input → scraped data review → activate)
- Lead detail view with conversation transcript
- Mobile-responsive widget CSS
- Exit intent detection (JavaScript mouse/scroll listeners)
- Behavioral triggers (setTimeout, scroll percentage tracking)

### **Weeks 5-6: Production Ready & Billing**

#### **Backend (Developer 1)**
- **Stripe** integration (Customer, Subscription, Payment Intent APIs)
- Credit metering system tracking usage
- Production deployment to **Vercel/Railway**
- Database migrations with **Alembic**
- **Sentry** error logging + monitoring setup
- **PostgreSQL** indexes for performance

#### **Frontend (Developer 2)**
- Analytics dashboard with **Chart.js** funnel visualization
- Widget embed code generator
- Billing page with **Stripe** checkout
- Production build optimization (code splitting, CDN via **Cloudflare**)
- Cross-browser testing

### **Tech Stack Summary by Component**

**Chat Widget:**
- Vanilla JS + Shadow DOM + Socket.io client

**Admin Dashboard:**
- Next.js 14 + Tailwind CSS + shadcn/ui + Chart.js

**Backend API:**
- FastAPI + SQLAlchemy + Alembic + Redis + Socket.io

**Database & Auth:**
- Supabase (PostgreSQL + Auth + Storage + RLS)

**AI System (Post-MVP):**
- OpenAI GPT-4 + Claude fallback + Custom Python orchestration

**External Services:**
- Stripe (payments) + Resend (email) + Google Ads API (tracking) + Puppeteer (scraping)

**DevOps:**
- Vercel (frontend) + Railway/Vercel (backend) + Cloudflare (CDN) + Sentry (monitoring)

This roadmap uses the exact tech stack from your architecture documents, delivering a revenue-generating MVP in 6 weeks with just the conversion scripts (no complex AI initially).

---

## Success Metrics

### **Client KPIs**
- **Primary**: Website visitor → booked appointment rate
- **Secondary**: Cost per lead, lead quality score
- **Tertiary**: Speed to lead contact, appointment show rate

### **Platform KPIs**
- Script conversion rates by industry
- Client retention rate
- Credits consumed per conversion
- A/B test velocity
- Client setup completion rate

---

## Competitive Advantages

### **Why We Win**
1. **We own the copy**: Clients can't break their own conversions
2. **Continuous optimization**: Every conversation makes us better
3. **Industry specialization**: Scripts designed for trades, not generic
4. **Speed to value**: Working in minutes, not hours
5. **Transparent ROI**: Clear attribution to ad spend

### **Moat Building**
- Proprietary script library from millions of conversations
- Industry-specific AI training
- Network effects from shared learning
- Integration depth with trade tools

---

## Pricing & Monetization

### **Core Revenue**
- Monthly SaaS subscriptions
- Credit overages
- Seat licensing

### **Growth Revenue**
- Custom script development
- Managed optimization service
- API access fees
- White-label licensing

### **Future Revenue**
- Lead marketplace
- Financing referrals
- Insurance partnerships
- Industry data insights

---

*End of Conversion-Focused Feature Specification*