# DocTalk - Technical Architecture & Stack

## Architecture Overview
DocTalk follows a client-server architecture with a React frontend and Node.js backend, connected via RESTful APIs.

```
┌─────────────────┐    HTTP/REST    ┌─────────────────┐    API Calls    ┌─────────────────┐
│   React Client  │ ←──────────────→ │  Node.js Server │ ───────────────→ │  Anthropic API  │
│                 │                  │                 │                  │                 │
│ - UI Components │                  │ - Express.js    │                  │ - Claude Model  │
│ - State Mgmt    │                  │ - Markdown Parse│                  │ - Text Analysis │
│ - Audio Service │                  │ - AI Integration│                  │                 │
└─────────────────┘                  └─────────────────┘                  └─────────────────┘
```

## Frontend Stack

### Core Framework
- **React 18** with TypeScript
  - *Why*: Component reusability, strong typing, excellent ecosystem
  - *Alternative considered*: Vue.js (chose React for team expertise)

### Styling & UI
- **Tailwind CSS**
  - *Why*: Rapid development, consistent design system, small bundle size
  - *Alternative considered*: Material-UI (too heavy for MVP)

### State Management
- **React Context + useReducer**
  - *Why*: Simple, built-in, sufficient for MVP scope
  - *Future consideration*: Zustand for complex state

### HTTP Client
- **Axios**
  - *Why*: Request/response interceptors, better error handling than fetch
  - *Features needed*: API error handling, loading states

## Backend Stack

### Runtime & Framework
- **Node.js + Express.js + TypeScript**
  - *Why*: Fast development, JavaScript consistency, excellent AI SDK support
  - *Alternative considered*: Next.js API routes (chose separate backend for scalability)

### Markdown Processing
- **markdown-it**
  - *Why*: Extensible, fast, supports plugins for future features
  - *Alternative considered*: marked.js (markdown-it has better plugin ecosystem)

### AI Integration
- **Anthropic Claude API**
  - *Why*: Superior text analysis, better explanations than GPT for educational content
  - *Backup*: OpenAI GPT-4 (if Claude unavailable)

## Audio Implementation

### Text-to-Speech
- **Web Speech API (SpeechSynthesis)**
  - *Why*: Native browser support, no external dependencies, works offline
  - *Fallback*: ElevenLabs API for premium voices (future feature)

## Development Tools

### Build & Dev
- **Vite** (frontend) + **tsx** (backend)
  - *Why*: Fast HMR, modern build tool, TypeScript support

### Code Quality
- **ESLint + Prettier**
  - Consistent code style
  - Catch common errors

### Testing (Phase 2)
- **Vitest** (unit tests)
- **Playwright** (e2e tests)

## Deployment Architecture

### MVP Deployment
- **Frontend**: Vercel
  - *Why*: Excellent React support, global CDN, automatic deployments
- **Backend**: Railway or Render
  - *Why*: Simple Node.js deployment, environment variable management

### Production Considerations
- **CDN**: Cloudflare (for static assets)
- **Monitoring**: Simple logging with structured JSON
- **Error Tracking**: Sentry (when scaling)

## Data Flow

### Document Processing Flow
```
1. User uploads/pastes markdown
2. Frontend sends to backend /api/parse
3. Backend uses markdown-it to extract paragraphs
4. Returns structured paragraph data
5. Frontend renders interactive UI
```

### AI Explanation Flow
```
1. User clicks "Explain" on paragraph
2. Frontend calls /api/explain with paragraph text
3. Backend sends context-aware prompt to Claude
4. Returns explanation to frontend
5. Display in sidebar/modal
```

## Security Considerations

### API Protection
- Rate limiting (express-rate-limit)
- Input validation and sanitization
- CORS configuration
- API key protection (environment variables)

### Data Privacy
- No server-side document storage
- Process documents in memory only
- No user tracking in MVP

## Performance Optimizations

### Frontend
- Code splitting (React.lazy)
- Memoization for expensive components
- Virtualization for large documents (future)

### Backend
- Response caching for identical explanations
- Request deduplication
- Streaming responses for large documents

## Folder Structure
```
doc-talk/
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── types/
│   │   └── utils/
│   ├── public/
│   └── package.json
├── server/
│   ├── src/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── middleware/
│   │   ├── types/
│   │   └── utils/
│   └── package.json
└── docs/
```

## Environment Variables
```bash
# Server
ANTHROPIC_API_KEY=sk-ant-...
PORT=5000
NODE_ENV=development
CORS_ORIGIN=http://localhost:3000

# Client
VITE_API_URL=http://localhost:5000/api
```

## Development Commands
```bash
# Install dependencies
npm install

# Development
npm run dev:client    # Start React dev server (port 3000)
npm run dev:server    # Start Node.js server (port 5000)
npm run dev           # Start both concurrently

# Build
npm run build:client
npm run build:server

# Deploy
npm run deploy
```