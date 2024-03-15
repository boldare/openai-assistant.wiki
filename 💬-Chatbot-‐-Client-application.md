The SPA application is based on the [Angular](https://angular.io/) framework. The application is a simple chatbot client that uses the `@boldare/ai-assistant` library to communicate with the assistant.

The configuration of the application is located in the [environment.ts](https://github.com/boldare/openai-assistant/blob/main/apps/spa/src/environments/environment.ts) file. 

You can change the configuration to match your environment.

| Name                   | Description                                                                        |
|------------------------|------------------------------------------------------------------------------------|
| `production`           | Set to `true` if you are building the application for production.                  |
| `appUrl`               | The URL of the application.                                                        |
| `apiUrl`               | The URL of the API application.                                                    |
| `websocketUrl`         | The URL of the WebSocket server.                                                   |
| `isThrewadMemorized`   | Set to `true` if you want to use the thread memory.                                |
| `isAudioEnabled`       | Set to `true` if you want to use the audio features.                               |
| `isTranscriptEnabled`  | Set to `true` if you want to use the transcript feature.                           |
| `isAttachmentsEnabled` | Set to `true` if you want to use the attachments feature.                          |
| `isReactionsEnabled`   | Set to `true` if you want to use the reactions feature.                            |
| `isConfigEnabled`      | Set to `true` if you want to use the configuration feature (config form).          |
| `isAutoOpen`           | Set to `true` if you want to open the chatbot automatically.                       |