# 🤖 Ai-Chatbot

A lightweight **Spring Boot REST API** that turns any prompt into an AI-generated reply by calling the **OpenAI Chat Completions API**.
Send a prompt over HTTP and get the model's answer back as plain text, ready to plug into a web or mobile front-end.

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-build-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-API-412991?style=flat-square&logo=openai&logoColor=white)

---

## ✨ Features

- `POST /api/chat` endpoint: send a prompt, receive the AI reply
- Clean layering: **Controller → Service → DTOs** (Java records)
- Uses Spring's modern **`RestClient`** to call the OpenAI API
- Model, API URL and API key are set in configuration, not hard-coded
- CORS enabled, so a browser front-end can call it directly

## 🏗️ How it works

```
Client ──POST /api/chat {prompt}──▶ AiBotController
                                        │
                                        ▼
                                   AiBotService ──Bearer token──▶ OpenAI Chat Completions API
                                        │
Client ◀────────── reply text ──────────┘
```

| Layer | Class | Role |
|---|---|---|
| Controller | `AiBotController` | Exposes `POST /api/chat` |
| Service | `AiBotService` | Builds the request, calls OpenAI, returns the first reply |
| Config | `OpenApiConfiguration` | Creates the `RestClient` pointed at the OpenAI API URL |
| DTOs | `AiBotPromptRequest`, `AiBotRequest`, `AiBotResponse` | Request/response shapes |

## 🚀 Getting started

**Prerequisites:** Java 17+ and an OpenAI API key.

```bash
git clone https://github.com/vimal451/Ai-Chatbot.git
cd Ai-Chatbot/Ai-chatbot

# provide your key as an environment variable (never commit it)
export OPENAI_API_KEY=your-key-here        # Windows: set OPENAI_API_KEY=your-key-here

./mvnw spring-boot:run                      # Windows: mvnw.cmd spring-boot:run
```

The API starts on `http://localhost:8080`.

## 📡 API

**`POST /api/chat`**

Request body:

```json
{ "prompt": "Explain microservices in one sentence." }
```

Example:

```bash
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{"prompt":"Explain microservices in one sentence."}'
```

Response: the model's reply as plain text.

## ⚙️ Configuration

Set in `src/main/resources/application.properties`:

| Property | Purpose |
|---|---|
| `openapi.api.key` | OpenAI API key, read from the `OPENAI_API_KEY` environment variable |
| `openapi.api.model` | Model to use |
| `open.api.url` | OpenAI Chat Completions endpoint |

## 🛣️ Roadmap

- [ ] Conversation history (multi-turn chat)
- [ ] Error handling for API failures and empty prompts
- [ ] Simple web chat UI
- [ ] Unit tests for the service layer

---

Built by [Vimal K Thomas](https://github.com/vimal451)
