# Node.js Practice Repository

A collection of Node.js learning exercises. The exercises build from basic JavaScript and HTTP server concepts to a TypeScript Express API with MongoDB, authentication, email, scheduled tasks, file storage, CORS, rate limiting, and Swagger documentation.

## Branches

| Branch | Focus |
|---|---|
| `master` | Interactive terminal example using `node:readline` |
| `homework1` | Native Node.js HTTP server and routing |
| `homework2` | Filesystem operations and recursive folder exploration |
| `homework3` | Express CRUD API with JSON-file persistence |
| `homework4` | TypeScript, Express, layered architecture, and file-based users |
| `homework5` | MongoDB, Mongoose models, Joi validation, and user management |
| `homework6` | Registration, login, password hashing, JWT access/refresh tokens |
| `homework7` | Email delivery and Handlebars templates |
| `homework8` | Action tokens for email verification and password recovery |
| `homework9` | Scheduled cron jobs and old-record cleanup |
| `homework10` | File uploads and AWS S3 storage |
| `homework11` | CORS, rate limiting, Swagger docs, and the most complete API |

## Run an Exercise

For the `master` branch:

```bash
node main.js
```

For TypeScript homework branches (from `homework4` onward):

```bash
git switch homework11
npm install
cp .env.example .env
npm run start:dev
```

Configure the variables in `.env`, including the server port, MongoDB URI, JWT secrets, SMTP credentials, and AWS settings where required.

## Technology

The later branches use Node.js, TypeScript, Express, Mongoose/MongoDB, Joi, bcrypt, JWT, Nodemailer, Handlebars, cron jobs, Express File Upload, AWS S3, CORS, rate limiting, Swagger, ESLint, Prettier, and Husky.
