# X-Clone Backend

A REST API for a social media application inspired by X (formerly Twitter). The backend provides Clerk-authenticated users, profiles and follows, posts and likes, comments, notifications, image uploads, and MongoDB persistence.

**Live deployment:** https://x-clone-backend-coral.vercel.app

[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)](https://expressjs.com)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)](https://mongoosejs.com)
[![Clerk](https://img.shields.io/badge/Auth-Clerk-6C47FF)](https://clerk.com)
[![Deployed on Vercel](https://img.shields.io/badge/Deployed-Vercel-000000?logo=vercel&logoColor=white)](https://vercel.com)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Running Locally](#running-locally)
- [API Reference](#api-reference)
- [Data Models](#data-models)
- [Middleware](#middleware)
- [Deployment](#deployment)
- [Available Scripts](#available-scripts)
- [Contributing](#contributing)
- [License](#license)

## Overview

This service is the REST API for the X-Clone mobile and web application. It is built with Express and ES modules, stores application data in MongoDB with Mongoose, authenticates requests through Clerk, and uses Cloudinary for image and media uploads.

The service is designed to be run locally or deployed to Vercel. In production, Vercel routes HTTP requests to `src/server.js` through the included `vercel.json` configuration.

## Features

- Clerk authentication middleware and protected API routes
- Clerk user synchronization with MongoDB
- Public profile lookup and authenticated profile updates
- Profile pictures and banner image uploads
- Follow and unfollow relationships
- Post creation with optional image uploads
- Home feed and user-specific feeds
- Post likes and unlikes
- Comments on posts
- Notifications for follows, likes, and comments
- Cloudinary image storage
- MongoDB models for users, posts, comments, and notifications
- Arcjet configuration and middleware module
- CORS, JSON requests, and Express trust-proxy configuration
- Vercel serverless deployment support

## Tech Stack

| Area | Technology |
| --- | --- |
| Runtime | Node.js |
| Framework | Express 5 |
| Database | MongoDB |
| ODM | Mongoose 8 |
| Authentication | Clerk Express |
| File uploads | Multer, Cloudinary |
| Request protection | Arcjet |
| Environment config | dotenv |
| Deployment | Vercel Node runtime |
| Module system | ECMAScript modules |

## Project Structure

```text
X-Clone-Backend/
├── src/
│   ├── config/
│   │   ├── arcjet.js             # Arcjet client configuration
│   │   ├── cloudinary.js         # Cloudinary credentials and client
│   │   ├── db.js                 # MongoDB connection
│   │   └── env.js               # Central environment configuration
│   ├── controllers/
│   │   ├── comment.controller.js
│   │   ├── notification.controller.js
│   │   ├── post.controller.js
│   │   └── user.controller.js
│   ├── middleware/
│   │   ├── arcjet.middleware.js  # Bot/rate-limit request protection
│   │   ├── auth.middleware.js    # Clerk route protection
│   │   └── upload.middleware.js  # Image upload validation
│   ├── models/
│   │   ├── comment.model.js
│   │   ├── notification.model.js
│   │   ├── post.model.js
│   │   └── user.model.js
│   ├── routes/
│   │   ├── comment.route.js
│   │   ├── notification.route.js
│   │   ├── post.route.js
│   │   └── user.route.js
│   └── server.js                 # Express app entry point
├── package.json
├── package-lock.json
├── vercel.json
└── README.md
```

## How It Works

A request enters `src/server.js`, which enables JSON parsing, Clerk middleware, CORS, and the application route groups:

```text
Client
  -> Clerk middleware
  -> /api/users, /api/posts, /api/comments, or /api/notifications
  -> route module
  -> authentication/upload middleware when required
  -> controller
  -> Mongoose model
  -> MongoDB / Cloudinary
```

The server connects to MongoDB during startup. When `NODE_ENV` is not `production`, it starts a local HTTP listener; in a production Vercel deployment, the exported Express app is handled by `@vercel/node`.

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm
- A MongoDB database
- A Clerk application
- A Cloudinary account
- An optional Arcjet account and API key

### 1. Clone the repository

```bash
git clone https://github.com/Taimoor-Shehzad/X-Clone-Backend.git
cd X-Clone-Backend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Create the environment file

Create a `.env` file in the project root:

```env
PORT=5000
NODE_ENV=development

CLERK_PUBLISHABLE_KEY=pk_test_your_key
CLERK_SECRET_KEY=sk_test_your_key

MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/x-clone

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

ARCJET_KEY=ajkey_your_key
ARCJET_ENV=development
```

### 4. Start the development server

```bash
npm run dev
```

The default address is:

```text
http://localhost:5000
```

The root health-check route returns:

```text
Hello from server
```

## Environment Variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `PORT` | Local use | Port used by the local Express server |
| `NODE_ENV` | Yes | Switches between local listening and Vercel/serverless mode |
| `CLERK_PUBLISHABLE_KEY` | Yes | Clerk publishable key |
| `CLERK_SECRET_KEY` | Yes | Clerk secret key used by server authentication |
| `MONGO_URI` | Yes | MongoDB connection string |
| `CLOUDINARY_CLOUD_NAME` | Yes | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Yes | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Yes | Cloudinary API secret |
| `ARCJET_KEY` | Optional* | Arcjet API key |
| `ARCJET_ENV` | Optional* | Arcjet runtime environment |

\* Arcjet modules are present in the source, but `arcjetMiddleware` is currently commented out in `src/server.js`.

Never commit real secret keys or database credentials.

## Running Locally

Development mode uses Node's built-in watch mode:

```bash
npm run dev
```

Production-style startup:

```bash
npm start
```

Both commands execute `src/server.js`. Set `NODE_ENV=production` to avoid starting a local listener and use the Express app through a compatible server or deployment platform.

## API Reference

All endpoint examples use the `/api` prefix.

### Users

| Method | Endpoint | Authentication | Description |
| --- | --- | --- | --- |
| `GET` | `/api/users/profile/:username` | No | Get a public profile by username |
| `PUT` | `/api/users/profile` | Yes | Update the current profile and optionally upload profile/banner images |
| `POST` | `/api/users/sync` | Yes | Sync the authenticated Clerk user with MongoDB |
| `GET` | `/api/users/me` | Yes | Get the authenticated user |
| `POST` | `/api/users/follow/:targetUserId` | Yes | Follow or unfollow a target user |
| `GET` | `/api/users` | Yes | List users |

### Posts

| Method | Endpoint | Authentication | Description |
| --- | --- | --- | --- |
| `GET` | `/api/posts` | No or client | Get all posts |
| `GET` | `/api/posts/:postId` | No or client | Get one post |
| `GET` | `/api/posts/user/:username` | No or client | Get posts for a username |
| `POST` | `/api/posts` | Yes | Create a post with optional image upload |
| `POST` | `/api/posts/:postId/like` | Yes | Like or unlike a post |
| `DELETE` | `/api/posts/:postId` | Yes | Delete a post owned by the authenticated user |

Create a text post with a JSON request:

```bash
curl -X POST http://localhost:5000/api/posts \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <clerk-session-token>" \
  -d '{"content":"Hello from X-Clone!"}'
```

Create a post with an image using multipart form data:

```bash
curl -X POST http://localhost:5000/api/posts \
  -H "Authorization: Bearer <clerk-session-token>" \
  -F "content=Photo post" \
  -F "image=@./photo.jpg"
```

### Comments

| Method | Endpoint | Authentication | Description |
| --- | --- | --- | --- |
| `GET` | `/api/comments/post/:postId` | No or client | Get comments for a post |
| `POST` | `/api/comments/post/:postId` | Yes | Create a comment |
| `DELETE` | `/api/comments/delete/:commentId` | Yes | Delete a comment owned by the authenticated user |

### Notifications

| Method | Endpoint | Authentication | Description |
| --- | --- | --- | --- |
| `GET` | `/api/notifications` | Yes | Get notifications for the authenticated user |
| `DELETE` | `/api/notifications/:notificationId` | Yes | Delete a notification |

### Health and root

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Returns `Hello from server` |

## Data Models

### User

Stores the Clerk user ID, usernames and names, profile metadata, images, followers, and following relationships.

### Post

Stores post content, image URL, author, and liked-by user references.

### Comment

Stores comment content, the related post, and the comment author.

### Notification

Stores notification type and references to the sender, recipient, post, and comment when relevant.

The Mongoose schemas are implemented in `src/models`.

## Middleware

### Authentication

`@clerk/express` is registered globally through `clerkMiddleware()`. Protected routes also use `protectRoute` from `src/middleware/auth.middleware.js` to reject unauthenticated requests.

### Uploads

`src/middleware/upload.middleware.js` uses Multer memory storage and is intended for image uploads.

- Multer destination: memory
- Supported field names: route-specific
- Cloudinary handles persistent image storage
- Post image, profile picture, and banner image flows are handled by the relevant controllers

### Arcjet

An Arcjet module and middleware are included under `src/config/arcjet.js` and `src/middleware/arcjet.middleware.js`. They are currently inactive because the middleware registration is commented out in `src/server.js`.

## Deployment

The repository includes `vercel.json` for Vercel serverless deployment:

- Entry file: `src/server.js`
- Node builder: `@vercel/node`
- All routes are forwarded to the Express application
- MongoDB must be reachable from the deployed environment
- Clerk, Cloudinary, and optional Arcjet variables must be configured in Vercel

Deploy manually or through a Git-connected Vercel project:

```bash
npx vercel
npx vercel --prod
```

Set `NODE_ENV=production` in the deployment environment. Also allow the MongoDB cluster, Clerk domains, and Cloudinary configuration required by the API.

Live instance:

```text
https://x-clone-backend-coral.vercel.app
```

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Run `src/server.js` with Node watch mode |
| `npm start` | Run `src/server.js` normally |
| `npm test` | Placeholder script; no test suite is configured yet |

## Contributing

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/add-comment-pagination
   ```

3. Implement the route, controller, validation, and model changes.
4. Test locally with MongoDB and Clerk configured.
5. Run the server and exercise the changed endpoints.
6. Open a pull request with setup and test details.

Please do not commit `.env` files, Clerk secrets, MongoDB credentials, or Cloudinary credentials.

## License

This project is currently marked as [ISC](https://opensource.org/license/isc-license-txt) in `package.json`.
