# Project Initialization Guide

## Overview
This guide provides step-by-step instructions for initializing new Jamstack projects using our standard tech stack. Following this guide ensures all projects start with consistent structure, configurations, and best practices.

## Table of Contents
- [Before You Begin](#before-you-begin)
- [Project Creation](#project-creation)
- [Initial Configuration](#initial-configuration)
- [DatoCMS Project Setup](#datocms-project-setup)
- [Git Repository Setup](#git-repository-setup)
- [Deployment Platform Setup](#deployment-platform-setup)
- [Essential Integrations](#essential-integrations)
- [Project Checklist](#project-checklist)

## Before You Begin

### Prerequisites
- Completed [Development Environment Setup](Development-Environment-Setup)
- Access to team's GitHub organization
- DatoCMS account with appropriate permissions
- Netlify/Vercel team access
- Project requirements document

### Required Information
Gather the following before starting:
- Project name and slug (URL-friendly version)
- Target deployment platform (Netlify or Vercel)
- Required integrations (Analytics, CMS environments, etc.)
- Domain name (if available)

## Project Creation

### 1. Initialize Next.js Project

```bash
# Create new Next.js project with TypeScript
npx create-next-app@latest project-name --typescript --tailwind --app

# Navigate to project
cd project-name
```

When prompted, use these settings:
- ✅ Would you like to use TypeScript? **Yes**
- ✅ Would you like to use ESLint? **Yes**
- ✅ Would you like to use Tailwind CSS? **Yes**
- ✅ Would you like to use `src/` directory? **Yes**
- ✅ Would you like to use App Router? **Yes**
- ✅ Would you like to customize the default import alias? **No**

### 2. Install Standard Dependencies

```bash
# Core dependencies
npm install @datocms/client graphql graphql-request @datocms/react-ui

# Development dependencies
npm install -D @types/node prettier eslint-config-prettier husky lint-staged

# Optional but recommended
npm install axios react-hook-form zod @vercel/analytics
```

### 3. Project Structure Setup

Create the standard folder structure:

```bash
# Create standard directories
mkdir -p src/{components,lib,hooks,utils,styles,types}
mkdir -p src/components/{common,layout,ui}
mkdir -p public/{images,fonts}
mkdir -p scripts
mkdir -p .github/workflows

# Create essential files
touch src/lib/datocms.ts
touch src/types/dato.ts
touch .env.example
touch .env.local
```

## Initial Configuration

### 1. TypeScript Configuration

Update `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "es5",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "paths": {
      "@/*": ["./src/*"],
      "@/components/*": ["./src/components/*"],
      "@/lib/*": ["./src/lib/*"],
      "@/hooks/*": ["./src/hooks/*"],
      "@/utils/*": ["./src/utils/*"],
      "@/types/*": ["./src/types/*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

### 2. ESLint Configuration

Create `.eslintrc.json`:

```json
{
  "extends": [
    "next/core-web-vitals",
    "prettier"
  ],
  "rules": {
    "react/no-unescaped-entities": "off",
    "@next/next/no-img-element": "off",
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn"
  }
}
```

### 3. Prettier Configuration

Create `.prettierrc`:

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false,
  "arrowParens": "always",
  "endOfLine": "lf"
}
```

### 4. Environment Variables

Create `.env.example`:

```bash
# DatoCMS
NEXT_PUBLIC_DATOCMS_API_TOKEN=
DATOCMS_API_TOKEN=
DATOCMS_PREVIEW_SECRET=
NEXT_PUBLIC_DATOCMS_ENVIRONMENT=main

# Site Configuration
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_SITE_NAME="Project Name"

# Analytics (optional)
NEXT_PUBLIC_GTM_ID=
NEXT_PUBLIC_GA_ID=

# Deployment
NETLIFY_SITE_ID=
VERCEL_PROJECT_ID=
```

### 5. Git Ignore

Update `.gitignore`:

```bash
# dependencies
/node_modules
/.pnp
.pnp.js

# testing
/coverage

# next.js
/.next/
/out/

# production
/build

# misc
.DS_Store
*.pem

# debug
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# local env files
.env*.local
.env

# vercel
.vercel

# typescript
*.tsbuildinfo
next-env.d.ts

# editor
.vscode/*
!.vscode/extensions.json
.idea
```

## DatoCMS Project Setup

### 1. Create DatoCMS Project

1. Log into DatoCMS
2. Create new project or clone from template
3. Configure project settings:
   - Project name
   - Timezone
   - Default locale

### 2. Create API Tokens

In DatoCMS Settings → API Tokens:

1. **Read-only Token** (for production):
   - Name: "Production Read-only"
   - Role: Read-only
   - Environments: Main

2. **Preview Token** (for development):
   - Name: "Preview/Development"
   - Role: Read-only
   - Environments: All

3. **Full-access Token** (for migrations):
   - Name: "Development Full Access"
   - Role: Admin
   - Environments: All

### 3. Setup DatoCMS Client

Create `src/lib/datocms.ts`:

```typescript
import { GraphQLClient } from 'graphql-request';
import { cache } from 'react';

export const client = new GraphQLClient('https://graphql.datocms.com/', {
  headers: {
    authorization: `Bearer ${process.env.DATOCMS_API_TOKEN}`,
    'X-Environment': process.env.NEXT_PUBLIC_DATOCMS_ENVIRONMENT || 'main',
  },
});

// Cache function for Next.js App Router
export const performRequest = cache(async (query: string, variables = {}) => {
  return client.request(query, variables);
});

// Preview client for draft content
export const previewClient = new GraphQLClient('https://graphql.datocms.com/', {
  headers: {
    authorization: `Bearer ${process.env.DATOCMS_API_TOKEN}`,
    'X-Environment': process.env.NEXT_PUBLIC_DATOCMS_ENVIRONMENT || 'main',
    'X-Include-Drafts': 'true',
  },
});
```

## Git Repository Setup

### 1. Initialize Git Repository

```bash
# Initialize git
git init

# Create initial commit
git add .
git commit -m "Initial commit: Next.js project setup"
```

### 2. Setup Git Hooks with Husky

```bash
# Install husky
npx husky-init && npm install

# Add pre-commit hook
npx husky add .husky/pre-commit "npm run lint-staged"
```

### 3. Configure Lint-Staged

Add to `package.json`:

```json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{json,md,mdx,css,scss}": [
      "prettier --write"
    ]
  }
}
```

### 4. Create GitHub Repository

```bash
# Add remote origin
git remote add origin git@github.com:your-org/project-name.git

# Push to main branch
git push -u origin main

# Create and switch to develop branch
git checkout -b develop
git push -u origin develop
```

### 5. Setup Branch Protection

In GitHub repository settings:
1. Go to Settings → Branches
2. Add rule for `main` branch:
   - ✅ Require pull request reviews
   - ✅ Dismiss stale pull request approvals
   - ✅ Require status checks to pass
   - ✅ Require branches to be up to date
   - ✅ Include administrators

## Deployment Platform Setup

### Netlify Setup

1. **Connect Repository**:
   - Log into Netlify
   - New site from Git
   - Connect GitHub repository

2. **Build Settings**:
   ```
   Build command: npm run build
   Publish directory: .next
   ```

3. **Environment Variables**:
   - Add all variables from `.env.example`
   - Set production values

4. **Deploy Contexts**:
   - Production: `main` branch
   - Preview: `develop` branch
   - Deploy previews: Pull requests

### Vercel Setup

1. **Import Project**:
   - Log into Vercel
   - Import Git repository
   - Select team/scope

2. **Framework Preset**:
   - Select Next.js
   - Root directory: `./`

3. **Environment Variables**:
   - Add all production variables
   - Configure preview variables

4. **Domain Settings**:
   - Add custom domain
   - Configure www redirect

## Essential Integrations

### 1. Analytics Setup

Google Tag Manager:
```typescript
// src/app/layout.tsx
import Script from 'next/script';

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <head>
        {process.env.NEXT_PUBLIC_GTM_ID && (
          <Script
            id="gtm-script"
            strategy="afterInteractive"
            dangerouslySetInnerHTML={{
              __html: `
                (function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
                new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
                j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
                'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
                })(window,document,'script','dataLayer','${process.env.NEXT_PUBLIC_GTM_ID}');
              `,
            }}
          />
        )}
      </head>
      <body>{children}</body>
    </html>
  );
}
```

### 2. Error Tracking

Consider setting up:
- Sentry for error tracking
- LogRocket for session replay
- Datadog for performance monitoring

### 3. Preview Mode

Create `src/app/api/preview/route.ts`:

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { draftMode } from 'next/headers';
import { redirect } from 'next/navigation';

export async function GET(request: NextRequest) {
  const { searchParams } = new URL(request.url);
  const secret = searchParams.get('secret');
  const slug = searchParams.get('slug');

  // Validate secret
  if (secret !== process.env.DATOCMS_PREVIEW_SECRET) {
    return NextResponse.json({ message: 'Invalid token' }, { status: 401 });
  }

  // Enable draft mode
  draftMode().enable();

  // Redirect to the path from the fetched post
  redirect(slug || '/');
}
```

## Project Checklist

Before considering the project initialized:

### Repository Setup
- [ ] Git repository created and pushed
- [ ] Branch protection rules configured
- [ ] README.md updated with project info
- [ ] Team members added as collaborators

### Configuration
- [ ] TypeScript configured
- [ ] ESLint and Prettier setup
- [ ] Husky pre-commit hooks working
- [ ] Environment variables documented

### DatoCMS
- [ ] Project created in DatoCMS
- [ ] API tokens generated and stored
- [ ] Client library configured
- [ ] Preview mode working

### Deployment
- [ ] Connected to Netlify/Vercel
- [ ] Environment variables configured
- [ ] Custom domain setup (if available)
- [ ] Deploy previews enabled

### Code Quality
- [ ] Initial build passes
- [ ] No TypeScript errors
- [ ] ESLint passing
- [ ] Sample page fetching DatoCMS content

### Documentation
- [ ] Project README updated
- [ ] Environment variables documented
- [ ] Setup instructions included
- [ ] Team notified of new project

## Next Steps

After initialization:
1. Review [Project Structure Standards](Project-Structure)
2. Set up [DatoCMS Content Models](Content-Modeling)
3. Implement [Component Architecture](Component-Architecture)
4. Configure [Testing Strategy](Testing-Strategy)

## Related Pages
- [Development Environment Setup](Development-Environment-Setup)
- [DatoCMS Setup](DatoCMS-Setup)
- [Deployment Guidelines](Deployment-Guidelines)
- [Git Workflow](Git-Workflow)

## Last Updated
June 9, 2025 - Initial guide created