# Inkwell — AI Article Generator

A web application that generates well-structured, 500-word articles on any topic using AI — built with a no-code automation backend and a custom frontend.

🔗 **Live Demo:** [https://preeminent-meringue-ae9a44.netlify.app](https://preeminent-meringue-ae9a44.netlify.app)
📦 **Repository:** [https://github.com/bengalqueen/ai-article-generator](https://github.com/bengalqueen/ai-article-generator)

## Overview

Inkwell lets users enter any topic and instantly receive a well-structured, AI-generated 500-word article. The project demonstrates how no-code automation tools can be combined with a custom frontend to build a functional AI-powered product without traditional backend infrastructure.

## How It Works

1. **Frontend** — A single-page HTML/CSS/JavaScript application where users enter a topic.
2. **Automation Workflow (Make.com)** — A webhook receives the topic, passes it to an AI model to generate the article, formats the response as JSON, and returns it to the frontend.
3. **AI Generation** — The article is generated in real time based on the user's topic, following a consistent structure (introduction, body, conclusion).

```
User Input (Topic)
      │
      ▼
  Webhook (Make.com)
      │
      ▼
  AI Model (Article Generation)
      │
      ▼
  JSON Formatting
      │
      ▼
  Response → Frontend Display
```

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript (vanilla, no frameworks)
- **Automation / Backend:** [Make.com](https://www.make.com) (webhook + AI integration)
- **AI Model:** OpenAI (via Make.com's OpenAI integration)
- **Hosting:** [Netlify](https://www.netlify.com)

## Features

- Clean, editorial-style UI inspired by print journalism
- Real-time article generation (~10–15 seconds per request)
- Robust response parsing to handle various API response formats
- Copy-to-clipboard functionality for generated articles
- Fully responsive design

## Running Locally

Since this project has no build step, you can run it directly:

1. Clone this repository
   ```bash
   git clone https://github.com/bengalqueen/ai-article-generator.git
   ```
2. Open `index.html` in your browser

> **Note:** The app calls a live Make.com webhook endpoint. To use your own backend, replace the `WEBHOOK_URL` constant in the `<script>` section of `index.html` with your own automation webhook URL.

## Project Structure

```
├── index.html      # Complete application (HTML + CSS + JS)
└── README.md        # Project documentation
```

## Author

Built as part of a technical assignment demonstrating automation workflow design and frontend integration skills.
