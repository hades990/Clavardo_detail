# Clavardo — Conversion-Focused Wireframe Specification

This document outlines every screen needed for our conversion-focused chatbot platform where **we control all copy** and clients only provide business facts.

---

## Design Principles
- **Conversion metrics front and center** - Every screen shows impact on conversion
- **No copy editing for clients** - Only factual inputs and selections
- **Real-time feedback** - Show live visitors and active conversions
- **Mobile-first admin** - Many trades work from phones
- **Visual data** - Charts over tables where possible

---

## 1) Authentication Flow

## 1.1 Sign In
- **Hero message**: "Welcome back to Clavardo"
- **Subheading**: "Your AI sales agent is ready"
- **Field**: Email only
- **CTA**: "Send Magic Link"
- **Helper text**: "We'll email you a secure login link"
- **Footer link**: "Don't have an account? Start free trial"

## 1.2 Sign Up
- **Headline**: "Start converting visitors in 3 minutes"
- **Subheading**: "Your AI sales agent captures 5x more leads"
- **Fields**:
  - Company name
  - Website URL
  - Work email
  - Card details (Stripe Elements)
- **Trust badges**:
  - "7-day free trial, then $199/month"
  - "Cancel anytime, no questions asked"
  - "Setup in 3 minutes"
- **CTA**: "Start Free Trial"
- **Fine print**: "No charges for 7 days. Cancel anytime."
- **Auto-action**: Scrape website immediately upon submit

---

## 2) Onboarding Wizard (3 Minutes Max)

### Step 1: Website Analysis (Automatic)
```
[Loading animation while scraping]
"Analyzing your website..."

✓ Found business name: [Company]
✓ Found phone: [Number]
✓ Found services: [List]
✓ Found service area: [City/Region]
✓ Found hours: [Schedule]

[Show extracted data in cards]

CTA: "Looks right!" / "Fix something"
```

### Step 2: Service Capacity (Essential facts only)
```
"Tell us your actual availability"

How many jobs can you handle per day?
[Slider: 1-20]

Do you offer emergency service?
[Toggle: Yes/No]

How far do you travel for jobs?
[Dropdown: 5-50 miles]

Typical response time?
[Buttons: <1 hour | Same day | Next day | 2-3 days]

CTA: "Continue"
```

### Step 3: Quick Advantages (Checkboxes only)
```
"What makes you different?" (Check all that apply)

□ Licensed & Insured [License #___]
□ Available 24/7
□ Free estimates
□ Same-day service
□ Warranty included [Duration dropdown]
□ Financing available
□ Senior/Military discounts
□ Family-owned
□ 10+ years in business
□ Price match guarantee

CTA: "Activate Chat!"
```

### Step 4: Instant Success
```
[Confetti animation]

"YOUR CHAT IS LIVE!"

Your website now converts 5x better.
We're watching for visitors right now.

[Show live embed preview]
[Copy button for embed code]

CTA: "Go to Dashboard"
```

---

## 3) Conversion Dashboard (Primary View)

### 3.1 Header Section
```
[Company Name]     [Environment: Production]     [Credits: 1,847/2,000]

LIVE NOW:
👁 8 visitors on site | 💬 3 active chats | 🔥 2 hot leads
```

### 3.2 Real-Time Conversion Funnel
```
TODAY'S PERFORMANCE                          [Date Range ▼]

[Visual funnel chart]
Visitors      →     Engaged      →     Contacted     →     Booked
  248              89 (36% ↑)         31 (35% →)        9 (29% ↑)

Compared to last period: +23% conversion rate
```

### 3.3 Active Conversations Feed
```
HAPPENING NOW:

[Avatar] Visitor from Google Ads
"I need emergency plumbing help"
Intent: EMERGENCY | Score: 95 🔥
[View Chat] [Alert Team]

[Avatar] Visitor from Organic
"Just checking prices"
Intent: RESEARCH | Score: 35
[View Chat]
```

### 3.4 Script Performance Panel
```
TOP PERFORMING SCRIPTS:

Opening Hook A: "Emergency help?"     [47% response ↑12%]
Opening Hook B: "2 slots left today"  [41% response ↑3%]
Opening Hook C: "Licensed tech here"  [38% response →]

[View All Tests]
```

### 3.5 Quick Actions Bar
```
[Copy Embed Code] [View Live Chat] [Download Report] [Invite Team]
```

---

## 4) Business Profile (Facts Only)

### 4.1 Company Information
```
BUSINESS FACTS (What visitors see)

Company Name: [____________]
Phone: [____________]
Email: [____________]
License #: [____________]
Years in Business: [Dropdown]
Website: [____________] [Re-scrape]
```

### 4.2 Service Configuration
```
SERVICES OFFERED                    Response Time    Starting Price
□ Emergency Plumbing                <1 hour          $150-300
□ Drain Cleaning                    Same day         $100-200
□ Water Heater Install              2-3 days         $800-2000
□ Bathroom Remodel                  1 week           $3000+
[Add Service]
```

### 4.3 Availability Settings
```
ACTUAL CAPACITY (Used for urgency claims)

Regular Hours:
Mon-Fri: [8am] to [6pm]    Capacity: [4] jobs/day
Saturday: [9am] to [2pm]    Capacity: [2] jobs/day
Sunday: [Closed]

Emergency Service: [Toggle On]
After-hours surcharge: [50]%

Holiday Schedule: [Configure]
```

### 4.4 Team Information
```
TEAM MEMBERS (For personalization)

[Photo] John Smith - Master Plumber
[Photo] Mike Jones - Journeyman
[Photo] Lisa Chen - Apprentice
[Add Team Member]

✅ Names will be used in chat: "John can be there by 2pm"
```

---

## 5) Conversion Analytics

### 5.1 Performance Overview
```
CONVERSION METRICS                    [Last 30 Days ▼]

[Line chart showing daily conversion rate]

Key Insights:
• Best day: Tuesday (42% conversion)
• Best time: 10am-12pm (38% conversion)  
• Best source: Google Ads (31% conversion)
```

### 5.2 Visitor Intelligence
```
VISITOR BREAKDOWN

[Donut chart]
45% Price Shoppers
25% Emergency Needs
20% Researchers
10% Ready to Book

Most Common Objections:
1. "Need to think about it" - 34%
2. "Too expensive" - 28%
3. "Getting other quotes" - 21%
```

### 5.3 Script Analytics
```
MESSAGE PERFORMANCE

[Bar chart comparing script variations]

Currently Testing: Emergency Opening Hook
Variant A: 67% conversion (1,234 conversations)
Variant B: 71% conversion (1,189 conversations)
Statistical Significance: 94%

[Declare Winner] [Keep Testing]
```

### 5.4 ROI Calculator
```
YOUR CONVERSION LIFT

Before Clavardo:
Website Visitors: 1,000/month
Form Fills: 20 (2% conversion)
Value: $10,000

With Clavardo:
Website Visitors: 1,000/month
Leads Captured: 120 (12% conversion)
Value: $60,000

ROI: 500% | Payback: 3 days
```

---

## 6) Lead Management

### 6.1 Lead List
```
CAPTURED LEADS                       [Filter ▼] [Export CSV]

[Hot badge] Sarah Johnson - 2 min ago
Emergency: Burst pipe
Score: 95 | Source: Google Ads
Status: New | Phone: (555) 123-4567
[View] [Call] [Text]

[Warm badge] Mike Chen - 18 min ago  
Service: Water heater quote
Score: 65 | Source: Organic
Status: Contacted | Phone: (555) 234-5678
[View] [Call] [Text]
```

### 6.2 Lead Detail View
```
LEAD INTELLIGENCE

Sarah Johnson
📱 (555) 123-4567
📧 sarah.j@email.com
📍 123 Main St, Springfield

Service Needed: Emergency plumbing
Urgency: HIGH (used "flooding" keyword)
Budget: Not discussed
Competition: Mentioned "ABC Plumbing"

CONVERSATION REPLAY:
[Full chat transcript]

RECOMMENDED ACTION:
Call immediately - 83% close rate for emergency calls within 5 minutes

[Call Now] [Send Text] [Book Appointment]
```

---

## 7) A/B Testing Center

### 7.1 Active Tests
```
RUNNING EXPERIMENTS

Test: Opening Message for Price Shoppers
Started: 3 days ago | Sample: 478 visitors

Variant A: "Free quotes in 30 seconds"
Performance: 34% → contact

Variant B: "See why we're 20% cheaper"  
Performance: 41% → contact

[Pause] [End Test] [View Details]
```

### 7.2 Test Library
```
PROVEN WINNERS (Use these)

Emergency Scripts:
🏆 "Water everywhere? Help in 60 seconds" - 81% conversion
🥈 "Emergency? Skip the wait" - 78% conversion
🥉 "24/7 help is here" - 72% conversion

Price Shopper Scripts:
🏆 "Compare our value inclusions" - 43% conversion
🥈 "Free quote beats their price" - 41% conversion
```

---

## 8) Integration Settings

### 8.1 Marketing Integrations
```
CONNECTED PLATFORMS

✅ Google Ads
Account: company@gmail.com
Conversion tracking: Active
Last sync: 2 minutes ago
[Settings] [Disconnect]

⚠️ Google Analytics
Not connected
[Connect Now - Boost Attribution]

⭕ Facebook Ads
Not connected
[Connect]
```

### 8.2 Business Tools
```
CALENDAR & CRM

Google Calendar:
Status: Connected
Available slots showing: Yes
[Sync Now] [Settings]

CRM Integration:
○ HubSpot
○ Salesforce  
● Pipedrive (Connected)
[Configure]
```

---

## 9) Mobile App Views (Simplified)

### 9.1 Mobile Dashboard
```
[Burger Menu] CLAVARDO [Notifications]

TODAY: 12 leads | 4 booked

LIVE NOW:
🔴 3 visitors | 2 chatting

RECENT LEADS:
[List of last 5 with call buttons]

[View Desktop Version]
```

### 9.2 Mobile Lead Alert
```
🔥 HOT LEAD

Sarah Johnson
"Pipe burst, water everywhere!"

Score: 95 | Emergency

[Call Now] [View Chat] [Assign]
```

---

## 10) Settings & Administration

### 10.1 Billing & Credits
```
CURRENT PLAN: Pro

Credits Used: 1,847 / 3,000
Resets in: 12 days

Auto-recharge: ON
Threshold: 10% remaining

[Upgrade Plan] [Buy Credits]
```

### 10.2 Team Management
```
TEAM MEMBERS              Role           Last Active
John (Owner)             Admin          Now
Mary                     Manager        2 hours ago
Bob                      View Only      Yesterday

[Invite Member] (2 seats remaining)
```

---

## 11) Embed Widget Configuration

### 11.1 Widget Appearance
```
VISUAL SETTINGS (Keep it simple)

Position: [Bottom Right ▼]
Color: [#] (Matches your brand)
Powered by Clavardo: ✓ (Builds trust)

[Preview on your site →]
```

### 11.2 Behavioral Triggers
```
WHEN TO APPEAR (We optimize the message)

Desktop:
□ After 5 seconds on page
☑ When scrolling up (confusion signal)
☑ On exit intent
□ After 50% scroll

Mobile:
☑ After 3 seconds
☑ On tap of phone number
□ On form field focus
```

---

## Component Library

### Status Badges
- 🔥 Hot Lead (80+ score)
- ♨️ Warm Lead (50-79 score)  
- ❄️ Cool Lead (<50 score)
- 🚨 Emergency (immediate need)
- 💰 High Value (big job)

### Quick Actions
- [Call] - Direct dial
- [Text] - SMS template
- [Book] - Calendar integration
- [Assign] - Route to team
- [Note] - Internal comment

### Performance Indicators
- ↑ Improving (green)
- → Stable (yellow)
- ↓ Declining (red)
- 🎯 Goal met
- ⚠️ Needs attention

### Empty States
- No leads yet: "Visitors coming soon! Share your website"
- No data: "Check back tomorrow for insights"
- Test running: "Gathering data... 47% complete"

---

## Critical UX Patterns

### Real-Time Everything
- Live visitor counter
- Active chat indicators
- Instant lead notifications
- Real-time conversion rates

### Progressive Disclosure
- Start with simple setup
- Add advanced features over time
- Hide complexity until needed
- Guide to next optimization

### Conversion Focus
- Every screen shows conversion impact
- No vanity metrics
- Clear cause and effect
- Celebrate wins (confetti on bookings)

---

## Mobile-First Considerations

### Thumb-Friendly
- CTAs at bottom of screen
- Swipe actions for leads
- Large tap targets
- Single-column layouts

### Speed Optimized
- Lazy load analytics
- Cache everything
- Offline capability
- Progressive web app

---

## What We DON'T Show Clients

### Hidden From View
- ❌ Script editing interfaces
- ❌ Message copywriting tools
- ❌ Complex AI settings
- ❌ Prompt engineering
- ❌ Response templates

### Why This Matters
Clients are trades experts, not conversion experts. We handle the psychology, they provide the facts. This separation ensures consistently high conversion rates across all clients.

---

*End of Conversion-Focused Wireframe Specification*