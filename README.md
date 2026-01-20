# AI App Builder Backend

Backend API for the AI App Builder platform.

## Features
- 🤖 AI-powered code generation
- 📦 GitHub repository creation
- 🚀 Vercel deployment integration
- 🔌 RESTful API

## API Endpoints

### Generate Code
POST /api/generate
Body: { "description": "...", "appType": "web|mobile|api|ai" }

### Deploy to GitHub
POST /api/deploy/github
Body: { "repoName": "...", "description": "...", "code": "...", "fileName": "..." }

### Deploy to Vercel
POST /api/deploy/vercel
Body: { "projectName": "...", "code": "..." }

## Setup

1. Install dependencies:
   npm install

2. Set environment variables (copy .env.example to .env):
   COMPOSIO_API_KEY=your_key
   COMPOSIO_ENTITY_ID=your_entity_id

3. Run the server:
   npm start

## Deploy to Vercel

vercel --prod
