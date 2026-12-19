# Toonify AI – real image generation

A small Node server + the Toonify web app. The server keeps your API key secret and calls an image model.

## How consistency works
1. **AI portrait** – each character gets one reference image, drawn from your description and optional photo.
2. **Every scene** – the portraits of the characters in that scene are sent to the image model as reference images with the instruction to keep face, hair and outfit identical.
Tip: write clear, specific descriptions, and re-do a portrait until you love it before rendering scenes.

## A. Test for free (mock mode, no key)
    npm install
    npm run mock
Open http://localhost:3000. Pictures are purple placeholders. This proves the whole flow works.

## B. Turn on real images
1. Create an OpenAI API account, add billing credit, and create a key (platform.openai.com > API keys).
2. GPT Image models may require "API Organization Verification" (Settings > Organization > General).
3. `cp .env.example .env` and set `OPENAI_API_KEY=...` (and `APP_PASSWORD=` to protect your bill).
4. `npm install && npm start` and open http://localhost:3000. The server prints "live".
5. Cost: roughly a few cents per medium image. Use Quality "Low" while testing.

## C. Put it online (use from your Android phone)
Render.com (or Railway/Fly): push this folder to a GitHub repo > New Web Service > Build `npm install`, Start `npm start` > add env vars `OPENAI_API_KEY`, `APP_PASSWORD` (and optionally `IMAGE_MODEL`). Open the URL on your phone; enter the access code in Studio.

## Test checklist
1. Characters tab: name + description (+ photo) > "AI portrait".
2. Story tab: paste a story > "Split into scenes".
3. Scenes tab (AI images) > "Generate all", then download a PNG.
4. Studio tab: type a prompt, tick characters, generate.
Troubleshooting: a "must be verified" error = finish step B2. 401 = access code. 429 = wait a few minutes.
Only upload photos you have the right to use.
