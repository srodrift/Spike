# Spike

Snap a photo of your meal, or type it or say it. Spike estimates how strongly it could raise your blood glucose, sketches the curve, and suggests ways to soften it.

**🏆 1st place at Ship It: The Product Builders' Hackathon**, hosted at Mixpanel HQ in San Francisco, November 2026. The first version was built in under two hours.

> Spike is for general education. It is not a medical device. Its curves are illustrative, not measurements or personal predictions. Never use them to make insulin or medication decisions.

## What it does

- **Reads a meal three ways:** photo, text or speech. It lists the foods and portions it found, and you can correct them.
- **Estimates impact:** a Low, Medium or High glycemic level with a one-sentence reason, an illustrative glucose curve and estimated calories.
- **Suggests changes:** food swaps, plus movement you can do after eating.
- **Adapts to the person:** Spike asks about pain, any exercise limits from a doctor, and where you are. It then offers a walk, an at-home, desk or gentle routine, or no exercise at all.
- **Maps a short walk:** it looks for a nearby park and a pedestrian route.
- **Reads results aloud,** falling back to the browser's own voice if the voice service is unavailable.
- **Shows your week,** with a demo mode kept separate from your real meals.

## Privacy

- Meal history and movement answers are stored in your browser, not in a server database.
- Meal photos and text are sent to an AI model for analysis.
- Analytics receive only a fixed list of event properties, never photos, food descriptions or movement answers.

## Built with

| Part | Tools |
| --- | --- |
| Web app | React, TypeScript, Vite, Tailwind CSS |
| API | Node.js 24, Express 5, Zod |
| Meal analysis | OpenAI model with a strict JSON schema |
| Voice | ElevenLabs, browser speech |
| Maps | Leaflet, OpenStreetMap, Overpass |
| Analytics | Mixpanel |
| Tests | Vitest, Playwright |

We built Spike with Replit Agent.

## Where things live

| Path | What's there |
| --- | --- |
| `artifacts/spike` | The web app and its tests |
| `artifacts/api-server` | The API: meal analysis, voice and analytics |
| `lib/api-spec` | The OpenAPI spec that generates the client and schemas |

## Run it

The project is set up for Replit, which routes the web app and the API together. The API uses these environment variables:

| Variable | Used for |
| --- | --- |
| `AI_INTEGRATIONS_OPENAI_API_KEY`, `AI_INTEGRATIONS_OPENAI_BASE_URL` | Meal analysis |
| `ELEVENLABS_API_KEY` | Voice summaries |
| `MIXPANEL_PROJECT_TOKEN` | Analytics |

To run the tests:

```sh
pnpm install
pnpm --filter @workspace/spike test
```

## Team

- **Sunny Rodrigues** ([@srodrift](https://github.com/srodrift)): lead developer, wrote most of the code and co-presented
- **Muhammad Aon Irfan Jokhio**: led ideation, did the market research and competitor analysis, and pushed for accessibility
- **Gurmeet Kumar**: made the presentation and co-presented with Sunny
- **George Lawendy**: played a crucial role in team building and helped with logistics
- **Hatem Elsisi**: helped with logistics and general support
