# AI Operations Stack 🤖

A complete, free, open-source stack for building an AI-powered operational workforce. Combines multi-agent orchestration, workflow automation, CRM, and business platform management into one cohesive system.

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    CrewAI (Brain)                            │
│         Multi-Agent Orchestration & Decision Making          │
│   • Sales Agent  • Customer Service Agent                    │
│   • Scheduling   • Follow-up Agent  • Marketing Agent        │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│                   n8n (Nervous System)                       │
│          Workflow Automation & System Integration            │
│  Gmail • Stripe • Shopify • Twilio • Google Calendar        │
│  Discord • Slack • Forms • APIs • Databases                 │
└──────────────────┬──────────────────────────────────────────┘
                   │
        ┌──────────┴──────────┐
        ▼                     ▼
┌──────────────────┐  ┌──────────────────┐
│   EspoCRM        │  │   ERPNext        │
│  (Memory Layer)  │  │  (Platform)      │
│                  │  │                  │
│ • Leads          │  │ • Accounting     │
│ • Contacts       │  │ • Invoicing      │
│ • Context        │  │ • Inventory      │
│ • History        │  │ • HR             │
│ • Notes          │  │ • Projects       │
│                  │  │ • Booking        │
│                  │  │ • Dashboards     │
└──────────────────┘  └──────────────────┘
```

## 📦 Stack Components

### 1. **CrewAI** - Core Agent Brain
- **GitHub:** [joaomdmoura/crewAI](https://github.com/joaomdmoura/crewAI)
- **Purpose:** Multi-agent orchestration with role-based coordination
- **Features:**
  - Autonomous workflows
  - Task delegation between agents
  - Persistent memory
  - Tool integration (MCP tools)
  - Multiple AI model support
- **License:** MIT
- **Setup:** See `/docs/01-crewai-setup.md`

### 2. **n8n** - Workflow Automation Layer
- **GitHub:** [n8n-io/n8n](https://github.com/n8n-io/n8n)
- **Purpose:** "Nervous system" - connects all systems and triggers actions
- **Features:**
  - 400+ pre-built integrations
  - Visual workflow builder
  - Self-hosted (no vendor lock-in)
  - Webhook support
  - Schedule-based automation
- **License:** Fair-code (free to self-host)
- **Setup:** See `/docs/02-n8n-setup.md`

### 3. **EspoCRM** - Memory & Context Layer
- **GitHub:** [espocrm/espocrm](https://github.com/espocrm/espocrm)
- **Purpose:** Persistent customer data, context, and conversation history
- **Features:**
  - Customer relationship management
  - Lead tracking and qualification
  - Activity/interaction history
  - Custom fields and entities
  - API for external integrations
- **License:** AGPL-3.0
- **Setup:** See `/docs/03-espocrm-setup.md`

### 4. **ERPNext** - Business Platform Foundation
- **GitHub:** [frappe/erpnext](https://github.com/frappe/erpnext)
- **Purpose:** Admin dashboard, services, booking, and multi-division management
- **Features:**
  - Accounting & invoicing
  - CRM integration
  - HR & payroll
  - Project management
  - Inventory & stock
  - Booking/appointment system
  - Multi-tenant ready
- **License:** GNU GPLv3
- **Setup:** See `/docs/04-erpnext-setup.md`

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- Git
- Python 3.8+ (for CrewAI)
- Node.js 16+ (for n8n)

### Deploy All Components (Docker Compose)

```bash
git clone https://github.com/fullyfsolutions-max/ai-ops-stack.git
cd ai-ops-stack

# Start all services
docker-compose up -d

# Wait for services to initialize (2-3 minutes)
docker-compose logs -f

# Access the services
# - n8n: http://localhost:5678
# - EspoCRM: http://localhost:8080
# - ERPNext: http://localhost:8000
# - CrewAI: configured locally (Python)
```

See `/docker-compose.yml` for full configuration.

## 📚 Documentation

- **[Architecture & Integration Guide](/docs/00-architecture.md)** - How all components work together
- **[CrewAI Setup Guide](/docs/01-crewai-setup.md)** - Agent orchestration configuration
- **[n8n Setup Guide](/docs/02-n8n-setup.md)** - Workflow automation setup
- **[EspoCRM Setup Guide](/docs/03-espocrm-setup.md)** - CRM & memory configuration
- **[ERPNext Setup Guide](/docs/04-erpnext-setup.md)** - Business platform setup
- **[Integration Workflows](/docs/05-integration-workflows.md)** - Pre-built n8n workflows
- **[API Reference](/docs/06-api-reference.md)** - How components communicate
- **[Deployment Guide](/docs/07-deployment.md)** - Production deployment
- **[Troubleshooting](/docs/08-troubleshooting.md)** - Common issues & solutions

## 🔄 Integration Examples

### Example 1: Lead Form → AI Analysis → CRM → Invoice

```
Lead Form Submitted
    ↓ (Webhook)
n8n captures form data
    ↓
Triggers CrewAI workflow
    ↓
AI analyzes lead quality & categorizes
    ↓
n8n creates contact in EspoCRM
    ↓
n8n creates invoice in ERPNext
    ↓
n8n sends SMS to sales team (Twilio)
    ↓
n8n schedules follow-up in Google Calendar
```

**n8n Workflow:** See `/workflows/lead-intake-workflow.json`

### Example 2: Customer Service Inquiry → Smart Response → Ticket

```
Slack message received
    ↓
n8n captures in webhook
    ↓
Triggers customer service agent (CrewAI)
    ↓
Agent queries EspoCRM for customer history
    ↓
AI generates contextual response
    ↓
n8n posts response to Slack
    ↓
n8n creates ticket in ERPNext if escalation needed
```

**n8n Workflow:** See `/workflows/customer-service-workflow.json`

### Example 3: Scheduled Follow-ups

```
Daily schedule (n8n)
    ↓
Query EspoCRM for follow-up leads (48hrs no contact)
    ↓
CrewAI generates personalized follow-up messages
    ↓
n8n sends via email (Gmail), SMS (Twilio), or LinkedIn
    ↓
Log interactions in EspoCRM
    ↓
Update lead status in ERPNext
```

**n8n Workflow:** See `/workflows/scheduled-followups-workflow.json`

## 🏢 Multi-Division Support

ERPNext is configured to support multiple service divisions under one umbrella:

```
Your Company (ERPNext)
├── Sales Division
├── Customer Service Division
├── Support Division
└── Consulting Division
```

Each division can have:
- Separate teams (ERPNext Teams)
- Division-specific workflows (n8n)
- Custom CRM views (EspoCRM)
- Individual agents (CrewAI)

See `/docs/05-multi-division-setup.md` for detailed configuration.

## 🛠️ Customization

### Add a New Agent Type

1. Create agent in CrewAI: `/agents/your-agent.py`
2. Create n8n workflow trigger: `/workflows/your-agent-trigger.json`
3. Create EspoCRM custom entity (if needed)
4. Document in `/docs/agents/your-agent.md`

See `/examples/adding-new-agent.md` for step-by-step guide.

### Add a New Integration

1. Add to n8n (visual builder or API)
2. Create workflow: `/workflows/your-integration.json`
3. Document in `/docs/integrations/your-integration.md`

## 📊 Key Metrics & Monitoring

- **CrewAI:** Agent task completion, token usage, errors
- **n8n:** Workflow execution count, error rates, execution times
- **EspoCRM:** Lead conversion rate, customer lifetime value, interaction count
- **ERPNext:** Revenue, invoice aging, team productivity

All components have built-in dashboards. See `/docs/monitoring.md` for setup.

## 🔒 Security

- All components run locally (no cloud vendor lock-in)
- API keys stored in environment variables (see `.env.example`)
- Database encryption supported
- User authentication & RBAC in all components
- See `/docs/security.md` for best practices

## 💰 Cost Breakdown

| Component | Self-Hosted Cost | Cloud Equivalent |
|-----------|------------------|-----------------|
| CrewAI | Free (+ LLM API costs) | $200-500/mo |
| n8n | Free | $200-2000/mo |
| EspoCRM | Free | $50-300/mo |
| ERPNext | Free | $300-1000/mo |
| **Total** | **~$0 (infra only)** | **$750-3800/mo** |

*LLM API costs (OpenAI, Anthropic, etc.) are separate and scale with usage.*

## 📝 License

This project template is provided as-is. Individual components have their own licenses:
- CrewAI: MIT
- n8n: Fair-code
- EspoCRM: AGPL-3.0
- ERPNext: GNU GPLv3

See each component's repository for full license details.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 📧 Support

- **CrewAI Issues:** [GitHub Issues](https://github.com/joaomdmoura/crewAI/issues)
- **n8n Issues:** [GitHub Issues](https://github.com/n8n-io/n8n/issues)
- **EspoCRM Issues:** [GitHub Issues](https://github.com/espocrm/espocrm/issues)
- **ERPNext Issues:** [GitHub Issues](https://github.com/frappe/erpnext/issues)

## 🗺️ Roadmap

- [ ] Pre-built agent templates (sales, support, scheduling, etc.)
- [ ] Pre-built n8n workflow library
- [ ] Kubernetes deployment manifests
- [ ] Multi-tenant configuration guide
- [ ] AI model comparison & optimization guide
- [ ] Mobile app integration examples
- [ ] Advanced analytics dashboard
- [ ] Auto-scaling configuration

## 🎯 Vision

Build an **AI operational workforce infrastructure** that allows small to mid-size businesses to:
- Deploy AI agents in minutes, not months
- Integrate with existing tools without heavy coding
- Maintain complete data ownership (self-hosted)
- Scale operations with minimal additional headcount
- Reduce operational costs by 60-80%

---

**Created:** May 22, 2026  
**Last Updated:** May 22, 2026  
**Maintained by:** Fully FS Solutions
