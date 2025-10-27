# Workflow Recipes

Real-world workflow examples using DotRun across different team types and development scenarios. Each workflow provides complete setup instructions, script collections, and team collaboration patterns.

## Quick Navigation

- **[Full-Stack Development](workflows/Full-Stack-Development)** - React + Node.js + PostgreSQL teams
- **[DevOps Pipeline](workflows/DevOps-Pipeline)** - Kubernetes microservices management
- **[Data Science Team](workflows/Data-Science-Team)** - ML workflows and model deployment
- **[QA Automation](workflows/QA-Automation)** - Comprehensive testing automation
- **[Startup Development](workflows/Startup-Development)** - Rapid development for small teams

## Workflow Selection Guide

### By Team Size

| Team Size       | Recommended Workflows                                                |
| --------------- | -------------------------------------------------------------------- |
| 1-3 developers  | [Startup Development](workflows/Startup-Development)                 |
| 3-10 developers | [Full-Stack Development](workflows/Full-Stack-Development)           |
| 10+ developers  | [DevOps Pipeline](workflows/DevOps-Pipeline) + specialized workflows |

### By Technology Stack

| Stack               | Primary Workflow                                           | Additional Workflows                                       |
| ------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| React + Node.js     | [Full-Stack Development](workflows/Full-Stack-Development) | [QA Automation](workflows/QA-Automation)                   |
| Microservices + K8s | [DevOps Pipeline](workflows/DevOps-Pipeline)               | [Full-Stack Development](workflows/Full-Stack-Development) |
| Python + ML         | [Data Science Team](workflows/Data-Science-Team)           | [DevOps Pipeline](workflows/DevOps-Pipeline)               |
| Multi-platform      | [QA Automation](workflows/QA-Automation)                   | [DevOps Pipeline](workflows/DevOps-Pipeline)               |

### By Development Phase

| Phase          | Focus Areas                          | Recommended Workflows                                      |
| -------------- | ------------------------------------ | ---------------------------------------------------------- |
| **Prototype**  | Rapid development, simple deployment | [Startup Development](workflows/Startup-Development)       |
| **MVP**        | Testing, basic automation            | [Full-Stack Development](workflows/Full-Stack-Development) |
| **Scale**      | Infrastructure, monitoring, security | [DevOps Pipeline](workflows/DevOps-Pipeline)               |
| **Enterprise** | Compliance, multi-team, governance   | All workflows with enterprise patterns                     |

## Common Patterns

### Script Organization

All workflows follow consistent organization patterns:

```
bin/
├── development/     # Local development tools
├── testing/         # Test automation
├── deployment/      # Deployment scripts
├── monitoring/      # Health checks and monitoring
└── maintenance/     # Cleanup and maintenance
```

### Team Collaboration

Standard collaboration patterns used across workflows:

1. **Collection Import**: `dr import <repo> <name>`
2. **Daily Workflow**: Documented command sequences
3. **Code Review**: Automated validation scripts
4. **Documentation**: Comprehensive inline and markdown docs

### Environment Management

Consistent environment handling:

- **Development**: Local setup and testing
- **Staging**: Integration testing and QA
- **Production**: Secure deployment and monitoring

## Getting Started

### 1. Choose Your Workflow

Select the workflow that best matches your team size, technology stack, and development phase.

### 2. Import the Collection

Each workflow provides a Git repository you can import:

```bash
dr import <workflow-repo-url> <collection-name>
```

### 3. Customize for Your Team

Adapt the scripts and configurations to match your specific:

- Technology choices
- Deployment targets
- Team processes
- Security requirements

### 4. Establish Team Practices

Set up regular practices for:

- Collection updates
- Script maintenance
- Documentation updates
- New team member onboarding

## Advanced Multi-Workflow Setups

### Enterprise Multi-Team Setup

Large organizations often use multiple workflows:

```bash
# Shared infrastructure
dr import git@company.com/infrastructure.git infra

# Team-specific workflows
dr import git@company.com/frontend-tools.git frontend
dr import git@company.com/backend-tools.git backend
dr import git@company.com/data-tools.git data
dr import git@company.com/qa-tools.git qa

# Cross-team collaboration
dr infra/setup-environment team-a
dr frontend/deploy-staging
dr qa/test-environment staging
```

### Workflow Evolution

Teams often evolve through workflows as they grow:

1. **Start**: [Startup Development](workflows/Startup-Development)
2. **Grow**: [Full-Stack Development](workflows/Full-Stack-Development)
3. **Scale**: [DevOps Pipeline](workflows/DevOps-Pipeline)
4. **Specialize**: Add [Data Science](workflows/Data-Science-Team) or [QA Automation](workflows/QA-Automation)

## Best Practices

### Collection Management

- **Version Control**: Tag stable releases of collections
- **Documentation**: Keep README and docs updated
- **Testing**: Validate scripts before sharing
- **Security**: Review scripts for sensitive data

### Team Adoption

- **Gradual Rollout**: Start with one workflow, expand gradually
- **Training**: Ensure team understands DotRun concepts
- **Feedback**: Collect and incorporate team feedback
- **Maintenance**: Assign ownership for collection updates

### Customization Guidelines

- **Fork, Don't Modify**: Fork workflows to customize for your team
- **Contribute Back**: Share useful improvements with the community
- **Document Changes**: Maintain clear documentation of customizations
- **Stay Updated**: Regularly sync with upstream improvements

---

**Choose your workflow and get started!** Each workflow is designed to provide immediate value while scaling with your team's growth and changing needs.
