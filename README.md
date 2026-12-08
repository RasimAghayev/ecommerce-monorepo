# ecommerce-monorepo

![Views](https://hits.sh/github.com/RasimAghayev/ecommerce-monorepo.svg?label=views&color=6f42c1)

A Node.js e-commerce monorepo with multiple packages.

## Overview

This monorepo contains multiple packages for an e-commerce platform, including frontend applications, backend services, shared libraries, and infrastructure code.

## Stack

- Node.js 20+
- npm Workspaces (monorepo)
- ESLint for linting
- Multiple packages for different services

## Project Structure

```
ecommerce-monorepo/
├── packages/
│   ├── frontend/           # Frontend application(s)
│   ├── backend/            # Backend API service(s)
│   ├── shared/             # Shared utilities and types
│   └── ui/                 # Shared UI components
├── package.json            # Root package.json with workspaces
├── .github/
│   ├── workflows/          # GitHub Actions CI/CD
│   ├── ISSUE_TEMPLATE/     # Issue templates
│   └── dependabot.yml      # Dependabot configuration
├── .gitlab-ci.yml          # GitLab CI configuration
└── README.md               # This file
```

## Getting Started

### Prerequisites

- Node.js 20+
- npm 9+ (for workspaces support)

### Installation

```bash
# Clone the repository
git clone https://github.com/RasimAghayev/ecommerce-monorepo.git
cd ecommerce-monorepo

# Install dependencies (installs for all workspaces)
npm install

# Run development servers
npm run dev  # runs dev script in all packages
```

### Running Tests

```bash
# Run tests in all packages
npm test

# Run tests in specific package
npm test --workspace=packages/backend
```

### Linting

```bash
# Lint all packages
npm run lint

# Lint specific package
npm run lint --workspace=packages/frontend
```

## Packages

| Package | Description |
|---------|-------------|
| `@ecommerce/frontend` | Customer-facing web application |
| `@ecommerce/backend` | REST/GraphQL API service |
| `@ecommerce/shared` | Shared types, utilities, constants |
| `@ecommerce/ui` | Shared React/Vue component library |

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Support

See [SUPPORT.md](SUPPORT.md) for support options and resources.

## Security

See [SECURITY.md](SECURITY.md) for our security policy and vulnerability reporting process.