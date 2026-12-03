# BankBuddy – Your Smart Banking Assistant

A responsive college-project demonstration of a **rule-based banking FAQ chatbot**. BankBuddy uses predefined questions, keyword matching, conditions and a local FAQ database. It does not use OpenAI, ChatGPT, generative AI, machine learning, a backend or a banking API.

## Run locally

Requirements: Node.js 18+ and npm.

```bash
git clone https://github.com/iammaanas/Nashuka-chatbot.git
cd Nashuka-chatbot
npm install
npm run dev
```

Open the local URL printed by Vite (normally http://localhost:5173).

## Build

```bash
npm run build
npm run preview
```

## Features

- Rule-based chat with keyword matching, follow-up suggestions, fallback responses, session history and restart.
- FAQ library across savings accounts, loans, debit cards and banking services.
- FAQ search and expandable question/answer list.
- Reducing-balance EMI calculator.
- Demo customer-care page and simulated enquiry form.
- Admin customisation panel for name, welcome message, theme colours, font size, FAQ CRUD, contact details and JSON import/export.
- Browser local storage for FAQ, appearance and contact settings.
- Light/dark mode and responsive desktop/mobile layout.
- Security warning for sensitive banking credentials.

## Demo notes and safety

- The displayed customer-care phone number and email are fictional placeholders for the college demonstration.
- Banking explanations are general and illustrative. Rates, charges, limits, eligibility and account conditions vary by institution and can change.
- Never enter or share a real OTP, PIN, CVV, full card number or banking password.
- The admin panel is a demonstration control panel, **not production-grade authentication**.
- The enquiry form simulates submission in the browser; it does not transmit or store submitted contact details on a server.
- Customisations are stored in the current browser's local storage.

## Technology

React, TypeScript, Vite, Tailwind CSS and Lucide icons. No server or paid API is required.
