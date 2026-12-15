# Signify - Web Frontend

Web app that helps deaf and hearing people communicate through 1-on-1 video calls, with AI translation of a limited set of Vietnamese signs into text. No app installation needed.

> Fork of the team repository [EXE101-Signify/Signify-FE](https://github.com/EXE101-Signify/Signify-FE). The backend lives in [Signify-BE](https://github.com/EXE101-Signify/Signify-BE). University team project, 2026.

## My contribution

I worked on the **user interface** ([my commits](https://github.com/EXE101-Signify/Signify-FE/commits/main/?author=knguyen0307)).

- **App layout:** desktop layout and shared components (buttons, inputs, page header, section card)
- **Authentication UI:** register, forgot password, OTP verification and reset password screens
- **Chat UI:** conversation list, chat panel and conversation info
- **Account UI:** profile, settings and notifications pages

Video calling, AI integration and the backend were built by my teammates.

## Features

- 1-on-1 video calls in the browser (WebRTC)
- Sign-to-text subtitles during calls (beta, limited vocabulary)
- Chat, friends and notifications

## Tech stack

React, TypeScript, Vite, Tailwind CSS, React Router, STOMP over WebSocket, WebRTC

## Run locally

You need Node.js and a running Signify backend. Sign translation also needs the team's AI service.

```bash
npm install
cp .env.example .env   # set VITE_API_BASE_URL and VITE_AI_BASE_URL
npm run dev
```
