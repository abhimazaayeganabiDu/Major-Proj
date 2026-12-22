# Codelet

Codelet is a full-stack, LeetCode-style competitive coding platform where users can register, browse coding problems, write and execute code against test cases, track their submission history, and organize problems into custom playlists.

## Features

- **Authentication**: User registration with email verification, login/logout, password reset via email, session validation
- **Problem Management**: Admins can create, update, and delete coding problems; users can browse all problems and view their solved problems
- **Code Execution Engine**: Run code against test cases before submitting, or submit directly for evaluation
- **Submissions**: Full submission history per problem, including runtime and result, with per-problem submission counts
- **Playlists**: Create custom playlists to organize problems for structured practice

## Tech Stack

- **Backend**: Node.js, Express.js, [MongoDB / PostgreSQL — pick whichever you used]
- **Frontend**: [React — confirm]
- **Auth**: Session/token-based authentication with email verification flow

## API Overview

See [`api_endpoints.md`](./api_endpoints.md) for the full REST API reference, covering Auth, Problems, Code Execution, Submissions, and Playlists.

## Getting Started

\`\`\`bash
git clone https://github.com/abhimazaayeganabiDu/Major-Proj.git
cd Major-Proj

# Backend
cd Backend
npm install
npm run dev

# Frontend
cd ../frontend
npm install
npm run dev
\`\`\`

Set up your `.env` file with database connection string, JWT secret, and SMTP credentials for email verification.

## Status

Actively developed. Core features (auth, problem CRUD, code execution, submissions, playlists) are implemented; [mention here if anything is still in progress, e.g., "admin dashboard UI in progress"].
