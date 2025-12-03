# Spec-Kit Learning Hub 🚀

> **Master Spec-Driven Development for Building Production-Grade AI Applications**

A comprehensive learning resource for engineers building agentic AI systems using [GitHub's Spec-Kit](https://github.com/github/spec-kit). Learn how to leverage AI coding agents to generate production-ready code from specifications rather than vibe-coding your way through complex projects.

[![GitHub](https://img.shields.io/badge/GitHub-spec--kit-blue?logo=github)](https://github.com/github/spec-kit)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📚 What's Inside

This repository contains three comprehensive learning materials designed to take you from zero to expert in Spec-Driven Development:

### 1. 📖 [Spec-Kit Mastery Guide](./spec-kit-mastery-guide.md)
**The complete reference (13 parts, ~45 min read)**

Your comprehensive guide covering:
- Core concepts & paradigm shifts
- Installation & setup (multiple methods)
- The 6-step workflow explained in depth
- Advanced patterns for AI systems
- Integration with OpenAI Agents SDK, LangGraph, CrewAI, n8n
- Best practices for FastAPI + Next.js projects
- Real-world project walkthrough
- Troubleshooting guide

**Start here if:** You want a thorough understanding of Spec-Driven Development and its application to AI projects.

### 2. ⚡ [Quick Start Cheat Sheet](./spec-kit-quick-start.md)
**Essential commands & patterns (5 min read)**

Your go-to reference for:
- Installation commands (all methods)
- Project initialization options
- The 6-step workflow (condensed)
- Common starting patterns for different project types
- Maintenance & troubleshooting commands
- "Your First 15 Minutes" quick start

**Start here if:** You want to get productive immediately and reference commands as needed.

### 3. 🛠️ [Hands-On Tutorial](./spec-kit-hands-on-tutorial.md)
**Build a real RAG system (30-45 min hands-on)**

Build a production-grade system featuring:
- Multi-agent RAG architecture
- FastAPI backend with SQLModel
- Next.js 14 frontend with App Router
- OpenAI Agents SDK integration
- Real-time updates with WebSockets
- Complete step-by-step walkthrough

**Start here if:** You learn best by building and want a complete working example.

---

## 🎯 Who This Is For

This resource is specifically designed for:

- **Agentic AI Engineers** building multi-agent systems
- **Full-Stack Developers** using Next.js and FastAPI
- **AI/ML Engineers** working with LLMs and RAG systems
- **Solutions Architects** designing AI-powered applications
- **Technical Leaders** evaluating development methodologies

**Perfect for those working with:**
- OpenAI Agents SDK, Claude SDK
- LangChain, LangGraph, CrewAI
- n8n workflow automation
- FastAPI, SQLModel
- Next.js 14 (App Router)
- Modern AI/ML tooling

---

## 🚀 Quick Start

### Installation (2 minutes)

```bash
# Install uv (Python package manager)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install spec-kit globally
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git

# Verify installation
specify check
```

### Create Your First Project (1 minute)

```bash
# Initialize a new project
specify init my-ai-project --ai claude

# Navigate to project
cd my-ai-project

# Launch your AI agent (Claude Code in this example)
claude
```

### The 6-Step Workflow (In Your AI Agent)

```
/speckit.constitution   # 1. Define project principles
/speckit.specify        # 2. Describe what you want to build
/speckit.clarify        # 3. Fill knowledge gaps
/speckit.plan           # 4. Create technical architecture
/speckit.tasks          # 5. Break down into executable tasks
/speckit.implement      # 6. Build it!
```

**That's it!** Your AI agent will generate production-ready code following your specifications.

---

## 📖 Learning Paths

Choose the path that fits your learning style:

### Path 1: Fast Track (1 hour)
**For developers who want to start building immediately**

1. Read [Quick Start Cheat Sheet](./spec-kit-quick-start.md) (5 min)
2. Do [Hands-On Tutorial](./spec-kit-hands-on-tutorial.md) (45 min)
3. Reference [Mastery Guide](./spec-kit-mastery-guide.md) as needed

### Path 2: Deep Dive (3 hours)
**For engineers who want comprehensive understanding**

1. Read [Mastery Guide](./spec-kit-mastery-guide.md) Parts 1-4 (30 min)
2. Do [Hands-On Tutorial](./spec-kit-hands-on-tutorial.md) (45 min)
3. Read [Mastery Guide](./spec-kit-mastery-guide.md) Parts 5-13 (90 min)
4. Keep [Quick Start Cheat Sheet](./spec-kit-quick-start.md) bookmarked

### Path 3: Just-In-Time (Ongoing)
**For busy developers who learn as they build**

1. Bookmark [Quick Start Cheat Sheet](./spec-kit-quick-start.md)
2. Start your project with basic commands
3. Reference specific sections in [Mastery Guide](./spec-kit-mastery-guide.md) when needed
4. Do [Hands-On Tutorial](./spec-kit-hands-on-tutorial.md) when you have time

---

## 🎓 What You'll Learn

### Core Concepts
- What is Spec-Driven Development and why it matters
- How it differs from traditional development and "vibe-coding"
- When to use spec-kit vs. other approaches
- The paradigm shift: specifications as executable artifacts

### Practical Skills
- Installing and configuring spec-kit with various AI agents
- Writing effective project constitutions
- Creating detailed specifications (WHAT) without implementation details (HOW)
- Planning technical architectures for AI systems
- Working collaboratively with AI coding agents
- Debugging and troubleshooting common issues

### Advanced Patterns
- Building multi-agent systems with LangGraph
- Integrating OpenAI Agents SDK and Claude SDK
- Coordinating agents with CrewAI
- Orchestrating workflows with n8n
- Designing RAG systems with vector databases
- Implementing real-time updates with WebSockets
- Structuring FastAPI backends with SQLModel
- Building Next.js 14 frontends with App Router

---

## 🛠️ Prerequisites

### Required
- **Python 3.11+** - [Download](https://www.python.org/downloads/)
- **Git** - [Download](https://git-scm.com/downloads/)
- **uv** (Python package manager) - Installed via spec-kit setup
- **AI Coding Agent** - One of:
  - [Claude Code](https://www.anthropic.com/claude-code) (Recommended)
  - [Cursor](https://cursor.sh/)
  - [Windsurf](https://windsurf.com/)
  - [Gemini CLI](https://github.com/google-gemini/gemini-cli)
  - [Others supported](https://github.com/github/spec-kit#-supported-ai-agents)

### Recommended Knowledge
- Basic Python and JavaScript/TypeScript
- Familiarity with REST APIs
- Basic understanding of AI/LLM concepts
- Command-line comfort

### For Hands-On Tutorial
- Node.js 18+ and npm
- PostgreSQL (or Docker)
- Redis (or Docker)
- OpenAI API key (for tutorial example)

---

## 🌟 Key Features of Spec-Driven Development

### 🎯 Intent-Driven
Focus on **WHAT** you want to build and **WHY**, not the implementation details.

### 🤖 AI-Powered
Leverage advanced AI models to interpret specifications and generate code.

### 📋 Multi-Step Refinement
Systematic process: Constitution → Specify → Clarify → Plan → Tasks → Implement

### 🔄 Structured & Reproducible
Version-controlled specifications that evolve with your project.

### 🚀 Production-Ready
Not just prototypes - build maintainable, testable, production-grade applications.

### 🧩 Framework-Agnostic
Works with any tech stack: Python, JavaScript, .NET, Go, and more.

---

## 💡 Why Spec-Driven Development?

### Traditional Approach
```
Vibe-code → Fix bugs → Refactor → Hope it works → Repeat
```

**Problems:**
- Inconsistent architecture decisions
- Unclear requirements lead to rework
- Hard to maintain and extend
- Difficult to onboard new developers
- No clear audit trail of decisions

### Spec-Driven Approach
```
Define principles → Specify requirements → Clarify gaps → Plan architecture → Generate tasks → Implement systematically
```

**Benefits:**
- ✅ Clear, documented requirements
- ✅ Consistent architecture patterns
- ✅ Reduced rework and bugs
- ✅ Easy to review and validate
- ✅ Natural project documentation
- ✅ Smooth team collaboration
- ✅ Predictable outcomes

---

## 🔧 Supported AI Agents

| Agent | Support | Installation |
|-------|---------|-------------|
| **Claude Code** | ✅ Full | `specify init project --ai claude` |
| **Cursor** | ✅ Full | `specify init project --ai cursor-agent` |
| **Windsurf** | ✅ Full | `specify init project --ai windsurf` |
| **Gemini CLI** | ✅ Full | `specify init project --ai gemini` |
| **GitHub Copilot** | ⚠️ Limited | `specify init project --ai copilot` |
| **Roo Code** | ✅ Full | `specify init project --ai roo` |
| **Others** | See [docs](https://github.com/github/spec-kit#-supported-ai-agents) | Various |

---

## 📊 Project Structure

After initialization, your project will have:

```
my-ai-project/
├── .specify/
│   ├── memory/
│   │   └── constitution.md          # Project principles
│   ├── scripts/                      # Helper scripts
│   ├── specs/
│   │   └── 001-feature-name/
│   │       ├── spec.md              # Requirements
│   │       ├── plan.md              # Technical plan
│   │       ├── tasks.md             # Task breakdown
│   │       ├── data-model.md        # Database schema
│   │       ├── research.md          # Tech research
│   │       └── contracts/           # API contracts
│   └── templates/                    # Document templates
├── src/                              # Your source code
├── tests/                            # Your tests
├── CLAUDE.md                         # Agent context
└── README.md                         # Project README
```

---

## 🎯 Example Use Cases

### 1. RAG System with Multi-Agent Architecture
Build intelligent document Q&A with retrieval, synthesis, and citation agents.

**Stack:** FastAPI + SQLModel + Next.js + OpenAI Agents SDK + PostgreSQL (pgvector)

### 2. Customer Support Automation
Create a system with classifier, resolution, and escalation agents.

**Stack:** LangGraph + Redis + React + Claude SDK

### 3. Research Automation Workflow
Orchestrate planning, search, synthesis, and review agents.

**Stack:** CrewAI + n8n + FastAPI + Next.js

### 4. Code Review Assistant
Multi-agent system for static analysis, security checks, and improvement suggestions.

**Stack:** OpenAI Agents SDK + GitHub API + FastAPI

### 5. Content Generation Pipeline
Coordinated agents for research, writing, editing, and SEO optimization.

**Stack:** LangChain + Celery + PostgreSQL + React

---

## 🧪 Testing Your Knowledge

After completing the materials, you should be able to:

- [ ] Explain what Spec-Driven Development is and its benefits
- [ ] Install and configure spec-kit with your preferred AI agent
- [ ] Write effective project constitutions
- [ ] Create detailed specifications without implementation details
- [ ] Use the clarification workflow to fill knowledge gaps
- [ ] Plan technical architectures for AI systems
- [ ] Generate and execute task breakdowns
- [ ] Troubleshoot common issues
- [ ] Integrate spec-kit with OpenAI Agents SDK, LangGraph, or CrewAI
- [ ] Build production-ready applications using the workflow

**Want to test yourself?** Work through the [Hands-On Tutorial](./spec-kit-hands-on-tutorial.md) and build the complete RAG system!

---

## 🤝 Contributing

Found an issue or have suggestions for improving these materials?

1. **Open an Issue** - Describe what could be better
2. **Submit a Pull Request** - Fix typos, add examples, improve explanations
3. **Share Your Experience** - What worked well? What was confusing?

### Areas We'd Love Help With
- Additional real-world examples
- Integration guides for other frameworks
- Troubleshooting tips from your experience
- Translation to other languages
- Video tutorials

---

## 📝 License

This learning material is provided under the MIT License. See [LICENSE](LICENSE) file for details.

The underlying [Spec-Kit](https://github.com/github/spec-kit) tool is also MIT licensed and maintained by GitHub.

---

## 🙏 Acknowledgements

### Special Thanks
- **GitHub** for creating and open-sourcing [Spec-Kit](https://github.com/github/spec-kit)
- **John Lam** ([@jflam](https://github.com/jflam)) for pioneering work on Spec-Driven Development
- **Anthropic** for Claude Code and pushing AI-assisted development forward
- **The AI Engineering Community** for continuous feedback and improvements

### Inspired By
- GitHub's Spec-Driven Development methodology
- Modern AI agent frameworks (OpenAI Agents SDK, LangGraph, CrewAI)
- Production AI system patterns from real-world implementations

---

## 📞 Support & Community

### Get Help
- **GitHub Issues** - [Report bugs or ask questions](https://github.com/github/spec-kit/issues)
- **Official Docs** - [Spec-Kit Documentation](https://github.com/github/spec-kit)
- **Video Tutorial** - [Watch overview](https://www.youtube.com/watch?v=a9eR1xsfvHg)

### Stay Updated
- ⭐ Star the [official spec-kit repo](https://github.com/github/spec-kit)
- 👀 Watch for updates and new features
- 🐦 Follow discussions in AI engineering communities

---

## 🚀 Start Your Journey

Ready to transform how you build AI applications?

1. **Choose your path** from the learning paths above
2. **Install spec-kit** using the Quick Start commands
3. **Build your first project** with the hands-on tutorial
4. **Apply to your work** - start using spec-kit for real projects

### Quick Links
- 📖 [Read the Mastery Guide](./spec-kit-mastery-guide.md)
- ⚡ [Quick Start Cheat Sheet](./spec-kit-quick-start.md)
- 🛠️ [Hands-On Tutorial](./spec-kit-hands-on-tutorial.md)

---

## 💬 Feedback

Have thoughts on these materials? Found them helpful? Have suggestions?

Your feedback helps improve these resources for everyone. Please share your experience!

---

<div align="center">

**Built with ❤️ for the AI Engineering Community**

[⭐ Star](https://github.com/github/spec-kit) · [🐛 Report Bug](https://github.com/github/spec-kit/issues) · [💡 Request Feature](https://github.com/github/spec-kit/issues)

</div>

---

## 📌 Version Information

- **Spec-Kit Version:** Latest (check [official repo](https://github.com/github/spec-kit))
- **Materials Last Updated:** December 2024
- **Tested With:** 
  - Claude Code (Recommended)
  - Python 3.11+
  - Node.js 18+
  - Next.js 14
  - FastAPI 0.115+

---

## 🗺️ Roadmap

Planned additions to these materials:

- [ ] Video walkthroughs for each section
- [ ] Interactive quizzes and assessments
- [ ] More integration examples (Vercel AI SDK, Anthropic SDK)
- [ ] Advanced patterns (multi-tenant, observability, monitoring)
- [ ] Case studies from production deployments
- [ ] Comparison guides (when to use vs. alternatives)

**Want to contribute?** See [Contributing](#-contributing) section above.

---

<div align="center">

**Happy Building!** 🚀

*From vibe-coding to spec-driven excellence*

</div>
