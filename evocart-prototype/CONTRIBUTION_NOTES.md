# Contribution notes — complete before sharing

This file is intentionally a checklist, not a pre-written claim of authorship.

Record only work you personally complete and can explain:

- [ ] Ran the project locally and verified storefront rendering.
- [ ] Tested search, category filters and sorting.
- [ ] Tested product detail modal and favourites.
- [ ] Tested add/remove/update cart and local persistence.
- [ ] Tested demo checkout and understood why it is not a real payment flow.
- [ ] Tested Ask AI with several product/budget prompts and reviewed its matching logic.
- [ ] Tested speech input in a supported browser and documented permission/compatibility limits.
- [ ] Tested seller add/remove catalogue flows and CSV export.
- [ ] Made at least one meaningful code or UI improvement independently and recorded it below.

## My actual changes

Date | File/module | What I changed | How I tested it
---- | ----------- | -------------- | ---------------

## What I can explain in a technical discussion

- State and persistence: `app.js`, `localStorage`, `renderCart()`.
- Product discovery: `visibleProducts()`, search/category/sort event handlers.
- Assistant matching: `productRecommendations()` and `askAI()`.
- Voice interaction: browser `SpeechRecognition` / `webkitSpeechRecognition` with fallback.
- Seller workflows: `renderSeller()`, product form, CSV export.

Do not submit this note as proof of past work. Fill it only after you have personally performed and verified the listed activities.
