# AI Content Creator

An AI-powered social media content workflow for **any profession** — property agents, fitness coaches, bakeries, clinics, tutors, online sellers and more. Built for Malaysian creators, with output in **English, 中文, Bahasa Malaysia and தமிழ்**.

## Features

- **Profession quick-pick** — choose a common profession or type your own
- **Auto audience insight** — the AI works out the most relevant Malaysian audience segments for your profession
- **Style DNA** — paste your past posts so the AI writes in your voice
- **Step 1 · 7-day content calendar** — themes, hooks, key messages, formats and CTAs (export to Excel)
- **Step 2 · Ready-to-post caption** — Hook → Value → CTA, with emoji and hashtags
- **Step 3 · Visuals** — AI image prompt / image generation, talking-head Reels script, or cinematic drama script
- **Step 4 · Publish** — copy / export, or post to Facebook, Instagram and LinkedIn if configured

## Run it locally

Requires [Node.js](https://nodejs.org/) 18+.

```bash
npm install
cp .env.example .env      # Windows: copy .env.example .env
```

Open `.env` and add **one** AI key (`DEEPSEEK_API_KEY`, `OPENAI_API_KEY` or `ANTHROPIC_API_KEY`), then:

```bash
npm start
```

Open http://localhost:3000. On Windows you can also double-click `Start App.bat`.

Optional keys for image generation, HeyGen video and social auto-posting are documented inside `.env.example`.

> Never commit your `.env` file — it holds your API keys and is already listed in `.gitignore`.

## Credits

Based on the AI Insurance Content Creator by D Action Consultancy, generalised for any profession with a new "Studio" visual theme.
