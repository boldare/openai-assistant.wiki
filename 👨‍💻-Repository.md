The repository includes a library with an AI assistant as well as other useful parts:

| Name                    | Type          | Description                                                                                                                     |
| ----------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `@boldare/ai-assistant` | `library`     | A NestJS library based on the OpenAI Assistant for building efficient, scalable, and quick solutions for AI assistants/chatbots |
| `@boldare/ai-embedded`  | `library`     | The code enables embedding the chatbot on various websites through JavaScript scripts.                                          |
| `api`                   | `application` | Example usage of the `@boldare/ai-assistant` library.                                                                           |
| `spa`                   | `application` | Example client application (SPA) with a chatbot.                                                                                |

## Getting started

### Step 1: Install dependencies

```bash
npm install
```

### Step 2: Env variables

Set up your environment variables, copy the `.env.dist` file to `.env` file in the root directory of the project, and populate it with the necessary secrets.

```bash
cp .env.dist .env
```

### Step 3: Run applications

```bash
# Start the app (api and spa)
npm run start:dev

# Start the api
npm run start:api

# Start the spa
npm run start:spa
```

Now you can open your browser and navigate to:

| URL                            | Description                             |
| ------------------------------ | --------------------------------------- |
| http://localhost:4200/         | Client application (Angular)            |
| http://localhost:3000/         | API application, WebSockets (socket.io) |
| http://localhost:3000/api/     | API endpoints                           |
| http://localhost:3000/api/docs | API documentation (swagger)             |

### 🎉 Happy coding 🎉
