# Weave

**Conversations with structure. Arguments with direction.**

Weave is a structured discussion platform designed to transform fragmented online conversations into meaningful, interconnected exchanges of ideas.

Unlike conventional social media platforms, where discussions often dissolve into endless comment threads, Weave allows users to explicitly support, challenge, question and counter arguments.

## Live Demo

- **Application:** https://weave-ashen.vercel.app
- **Backend:** https://weave-backend-4202.onrender.com

## The Problem

Traditional discussion platforms have several limitations:

- Arguments become buried in nested comment threads.
- Agreement and disagreement lack explicit representation.
- Discussions become increasingly difficult to navigate.
- Popularity often overshadows reasoning.
- Context is lost as conversations grow.

Weave attempts to solve these problems by treating conversations as interconnected arguments rather than isolated comments.

## Core Features

- User registration and authentication.
- Secure session-based authentication.
- Creation and management of discussion threads called **Weaves**.
- Structured argument relationships.
- Reply-based conversations.
- User stance representation.
- Paginated message retrieval.
- Responsive web interface.
- Persistent discussion history.

## Argument Relationships

Every message can establish a relationship with another message.

| Relationship | Purpose |
|---|---|
| REPLY | Respond to an existing message |
| SUPPORT | Reinforce an argument |
| CHALLENGE | Dispute an argument |
| COUNTER | Present a counterargument |
| QUESTION | Request clarification or evidence |

Users can also express their overall stance within a Weave:

- SUPPORT
- CHALLENGE
- NEUTRAL

This creates a foundation for understanding not only what people say, but how their ideas relate to one another.

## Technology Stack

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- React Router
- Context API
- Lucide React

### Backend

- Node.js
- Express.js
- TypeScript
- Prisma ORM
- bcryptjs
- REST API

### Database and Infrastructure

- PostgreSQL
- Docker
- Vercel
- Render

## System Architecture

```text
              Client
        React + TypeScript
                 |
                 | REST API
                 |
         Express.js Server
                 |
        Authentication Layer
                 |
            Prisma ORM
                 |
            PostgreSQL
```

## Database Design

| Entity | Responsibility |
|---|---|
| User | User identity and credentials |
| Session | Authentication and session management |
| Weave | Individual discussion threads |
| Messages | Arguments and message relationships |
| WeaveStance | User positions within discussions |

Messages use self-referential relationships to connect arguments with existing messages, allowing discussions to evolve beyond conventional linear comment structures.

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/auth/me` | Retrieve authenticated user |
| POST | `/api/auth/logout` | Terminate session |

### Weaves

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/weaves` | Retrieve discussions |
| POST | `/api/weaves` | Create a discussion |
| GET | `/api/weaves/:id` | Retrieve a discussion |
| DELETE | `/api/weaves/:id` | Delete a discussion |

### Messages

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/weaves/:id/messages` | Retrieve paginated messages |
| POST | `/api/weaves/:id/messages` | Publish a message or argument |

## Getting Started

### Prerequisites

- Node.js
- npm
- PostgreSQL
- Docker (optional)
- Git

### Clone the Repository

```bash
git clone https://github.com/Dutirium/weave.git
cd weave
```

### Backend Setup

Navigate to the backend directory and install dependencies.

```bash
npm install
```

Configure the required environment variables, including the PostgreSQL connection string.

```env
DATABASE_URL=postgresql://username:password@localhost:5432/weave
PORT=5000
```

Initialize Prisma.

```bash
npx prisma generate
npx prisma migrate dev
```

Start the development server.

```bash
npm run dev
```

### Frontend Setup

Navigate to the frontend directory.

```bash
npm install
npm run dev
```

Configure the frontend to communicate with your backend API.

## Security

Weave incorporates several security mechanisms:

- Password hashing using bcrypt.
- HTTP-only session cookies.
- Server-side session validation.
- Session expiration.
- Protected routes.
- Cross-origin resource sharing configuration.
- Database-level uniqueness constraints.

## Roadmap

- [x] User authentication
- [x] Discussion creation and management
- [x] Structured argument relationships
- [x] User stance representation
- [x] Message pagination
- [x] Responsive web interface
- [x] Cloud deployment
- [ ] Interactive argument graph visualization
- [ ] User reporting and blocking
- [ ] Community moderation tools
- [ ] Real-time notifications
- [ ] Advanced discussion search
- [ ] AI-powered argument summarization
- [ ] Evidence and citation integration
- [ ] Native mobile application
- [ ] Google Play Store release

## Vision

Weave is built around a simple principle:

**The internet does not need more conversations. It needs better conversations.**

The long-term goal is to create a platform where ideas can be explored, challenged, refined and connected without losing their original context.

A space where disagreement becomes a tool for understanding rather than division.

## Contributing

Contributions, suggestions, bug reports and feature requests are welcome.

Open an issue to discuss potential improvements or submit a pull request.

## Author

**Rajat Kanyal**

- GitHub: [@Dutirium](https://github.com/Dutirium)

---

**Weave — Connecting ideas, not just people.**
