# EvoCart — AI-assisted shopping prototype

A responsive, browser-runnable prototype based on the themes and feature scope in the supplied **AI Enhanced E-Commerce Website** project report. It is designed as a demonstrable extension/prototype, not as a claim that the original report's entire proposed production stack has been rebuilt.

## Run it

1. Extract the ZIP.
2. Open `index.html` in a current browser (Chrome or Edge recommended).
3. For best results, serve the folder locally rather than opening it as a `file://` URL:

   **Python**
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

No build step, package installation, API key, or database is required.

## Implemented features

- Responsive storefront with a seeded product catalogue.
- Product search, category filters, sorting, product details and favourites.
- Shopping bag with quantity changes, removal, calculated subtotal and persistent browser storage.
- Demo checkout confirmation; it does not collect money or create a real order.
- “Ask AI” catalogue assistant with natural-language keyword/budget matching and product suggestions.
- Speech-to-text input using the browser Web Speech API where supported and permission is granted.
- Seller studio with add/remove inventory, computed catalogue metrics and CSV export.
- Local persistence via `localStorage` for catalogue, cart and favourites.

## Important implementation boundaries

This is a front-end prototype. The assistant uses transparent, rule-based matching over the local sample catalogue; it is **not** connected to the OpenAI API and should not be described as a production LLM/NLP service. Voice input depends on browser support and microphone permission. There is no live MongoDB database, Clerk authentication, Inngest workflow engine, payment gateway, shipping integration, or real seller account. The checkout action is a demo confirmation only. Product images are loaded from Unsplash and need an internet connection.

The supplied academic report describes a wider architecture involving Next.js, OpenAI API, MongoDB, Clerk, Inngest and Web Speech API. This prototype implements the user-facing experience and selected local behaviours in plain HTML, CSS and JavaScript so it can be run and inspected without credentials or external services.

## Suggested next development steps

1. Replace the local catalogue store with a backend API and MongoDB persistence.
2. Add a protected server-side OpenAI endpoint, secure API-key handling, prompt injection controls, rate limits and grounding against the product catalogue.
3. Add real authentication and role-based seller permissions.
4. Integrate a payment provider in test mode before any live payments.
5. Add automated tests, error handling, accessibility testing and deployment configuration.

## Academic and portfolio presentation

Use this as a **working prototype / extension developed with AI assistance**. Before presenting it, run it yourself, inspect the source, make changes you understand, test the features, and document your actual contributions. Do not state that you independently built the original group project or that the prototype uses backend services that are not present. A transparent description could be:

> “I developed and evaluated a browser-based prototype inspired by the conversational-commerce concept in my undergraduate group project. The prototype demonstrates catalogue discovery, local cart persistence, a rule-based product assistant, optional browser speech input, and seller-side catalogue management. I used AI assistance during implementation and reviewed and adapted the resulting code.”
