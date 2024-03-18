The repository includes a library with an AI assistant as well as other useful parts:

| Name                    | Description                                                                                                                     | More                                                                                                                 |
|-------------------------|---------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| `@boldare/openai-assistant` | A NestJS library based on the OpenAI Assistant for building efficient, scalable, and quick solutions for AI assistants/chatbots | [Documentation](https://github.com/boldare/openai-assistant/wiki/%F0%9F%A4%96-AI-Assistant)                          |
| `@boldare/ai-embedded`  | The code enables embedding the chatbot on various websites through JavaScript scripts.                                          | [Documentation](https://github.com/boldare/openai-assistant/wiki/%F0%9F%96%87-Integrating-Chatbot-into-Your-Website) | 
| `api`                   | Example usage of the `@boldare/openai-assistant` library.                                                                           | [Documentation](https://github.com/boldare/openai-assistant/wiki/%F0%9F%91%A8%E2%80%8D%F0%9F%92%BB-Repository)       |
| `spa`                   | Example client application (SPA) with a chatbot.                                                                                | [Documenation](https://github.com/boldare/openai-assistant/wiki/%F0%9F%92%AC-Chatbot-%E2%80%90-Client-application)   | 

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

More details you can find in the assistant [AI documentation](https://github.com/boldare/openai-assistant/wiki/%F0%9F%A4%96-AI-Assistant#step-2-env-variables).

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