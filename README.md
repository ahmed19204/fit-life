# FitLife — AI-Assisted Fitness & Nutrition Platform

FitLife is a web application for nutrition tracking, meal planning, progress monitoring, and AI-assisted user workflows. The project explores how a practical product can combine structured user data, progressive-web-app features, serverless backend services, and AI interactions while keeping authentication and data isolation in the application architecture.

## What It Demonstrates

- A multi-route JavaScript application with onboarding, meal tracking, progress views, and account features.
- Supabase-based authentication, PostgreSQL data storage, and row-level security policies.
- Serverless Edge Functions for AI-assisted text, image, recipe, and nutrition workflows.
- Input validation, request timeout handling, caching, and a Progressive Web App experience.

## Architecture

```text
Browser application
  ├─ Supabase Auth and PostgreSQL
  ├─ Edge Functions for AI workflows
  └─ Service Worker for PWA behaviour

AI workflows: client request → Edge Function → AI provider → validated response
```

## Technology

| Area | Technology |
|---|---|
| Frontend | JavaScript, ES Modules, Vite, Tailwind CSS |
| Backend | Supabase Auth, PostgreSQL, Row Level Security, Edge Functions |
| AI workflows | Gemini API through server-side Edge Functions |
| Product delivery | PWA manifest, service worker, responsive web interface |

## Key Capabilities

The repository includes account onboarding, meal and nutrition data tracking, dashboard and progress views, AI-assisted chat and recipe workflows, and image/text input paths for food-related analysis. Sensitive provider credentials are designed to remain in server-side secrets rather than the browser bundle.

## Responsible Use

FitLife is a software portfolio project. It does not provide medical advice, and AI-generated outputs are not a substitute for qualified nutritional or medical guidance.

## Run Locally

```bash
npm install
cp .env.example .env
npm run build
node --env-file=.env server.js
```

Add only your own development values to local environment files. Never commit real keys or user data.

## Project Scope

Maintained as a personal technical portfolio project by Ahmed Hussien Attia. The repository is intended to demonstrate product engineering, AI integration patterns, and secure data-handling design.

## Limitations and Next Steps

A production deployment requires a configured Supabase project, server-side secrets, and independent testing of AI outputs, authentication flows, and data-access policies. Future work can add automated tests, deployment monitoring, and measured usability or model-quality evaluation.
