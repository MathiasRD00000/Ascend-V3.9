# ASCEND 3.9 — Visual guides, simple themes and a discoverable assistant

ASCEND 3.9 builds directly on V3.8 and keeps the preferred V3.4 visual identity. It makes personalization simpler, gives the assistant its own navigation destination, expands the guide reader with a large visual introduction and keeps the secure live AI and product-research integration. The focused home screen remains simple while the most useful tools are easier to discover.

## Run it

This is a static browser app with no frontend build step. The optional `api/` functions provide live AI and product research when deployed to a supported serverless host.

1. Extract the ZIP file.
2. Open `index.html` in a modern browser, or publish the folder to a static host such as GitHub Pages.
3. Existing ASCEND data remains in the browser under the `ascend-progress-v1` local-storage key.
4. Use **Settings** to change the existing appearance palette, edit personalization or export a backup.

## What changed in 3.8

- **Custom workspace themes:** seven color controls, HEX inputs, live preview, contrast warnings, saved themes, renaming, theme switching and a V3.4 reset.
- **Readable interface:** stronger supporting-text contrast, larger minimum paragraph and chat text, improved line spacing, and a saved text-size setting.
- **Conversational helper:** natural greetings and context-aware conversation flow. The local guide helper remains clearly labelled as Guide Mode when no server is connected.
- **Live AI integration:** optional secure server-side OpenAI Responses API endpoint for natural answers. It is not active on GitHub Pages unless a separate secure API service is configured.
- **Dynamic product research:** live product-intent requests use web search and source citations rather than the fixed V3.7 examples. Product cards require a cited product page. Product imagery is only shown when a direct source image is available.
- **Secure setup:** added `api/health.js` and `api/chat.js`; API keys are read from private hosting environment variables and are never included in the public frontend.


## What changed in 3.9

- **Simpler personalization:** six ready-made V3.4 palettes plus one exact custom accent color using a color picker or HEX input. The active accent is previewed across the live workspace and saved locally.
- **Assistant is easy to find:** a dedicated **Ask ASCEND** destination appears in the desktop navigation, mobile navigation and home screen. Face & Skin also links directly to it.
- **Conversation continuity:** assistant requests include a short record of products already shown so the live research flow can avoid repeating the same suggestions unless the user asks for them.
- **Immersive guides:** each guide receives a large, topic-matched visual introduction and a wider reading area. Current-chapter reading, progress and existing content remain intact.
- **Readability:** stronger text contrast, larger guide copy, more visible navigation and a simpler adjustable text-size control.
- **Preserved V3.8 integrations:** the existing secure server-side AI and web-search endpoints remain available. GitHub Pages still runs the local Guide Mode only; live AI and current product search require the API to be deployed separately.

## What changed in 3.7

- **Original V3.4 visual identity retained:** the existing layout foundation, typography direction, color palettes, cards and familiar workspace shell remain in place. V3.5's editorial redesign is not used.
- **Simpler home screen:** a focused Main Focus panel, one continue/start guide, a small daily check-in and three clear shortcuts replace the old carousel, multiple statistics, inspiration rail and duplicated dashboard content.
- **Simpler navigation:** primary destinations are grouped into Home, Explore, Daily Life and My Space. Less-frequently used tools are grouped under **More tools**. Mobile navigation uses Home, Guides, Routines and More.
- **Simpler guide library controls:** one search field, category and status dropdowns, and a sort control replace multiple rows of filter chips.
- **Focused guide reader:** a guide displays one chapter at a time. The complete 12-part guide remains available through the chapter menu and previous/next controls. The selected chapter is saved locally.
- **Existing guides retained:** all 13 topic-specific guides and the V3.4 chapter content remain available. This release focuses on clarity and navigation rather than replacing the educational material with generic filler.
- **Existing functionality preserved:** personalization, one Main Focus, routines, wellness notes, grooming, style, wardrobe, goals, product collection, progress, saved guides, step completion, appearance settings and backup import/export remain available.
- **No active photo feature:** future photo-assisted skincare guidance remains unimplemented. There is no image upload, scanner, AI endpoint or photo storage in this release.

- **Face & Skin hub:** a visual space for existing skin guides, researched product examples, and a visual wellbeing library.
- **Product examples researched:** illustrative options include a gentle cleanser, moisturizer and SPF50 face sunscreen. The cards use retailer images and links; current prices are not hard-coded.
- **Ask ASCEND:** a dedicated assistant destination with session-only messages. It offers reviewed guide answers in static mode and uses the live AI integration when the secure server is connected.
- **Visual tutorials:** includes gentle neck posture/mobility, eye comfort, eyebrow grooming and under-eye information, with links to healthcare sources.
- **Photo feature stays inactive:** no photo upload, face scanner or pretend analysis has been added.

## Project files

- `index.html` — app shell and script/style loading.
- `styles.css` — original ASCEND styling foundation.
- `app.js` — original local-first application behavior and storage model.
- `guide-catalog.js` — 13 guide records.
- `v3.js`, `v3.css` — personalization, onboarding and guide progress foundation.
- `v34.js`, `v34.css` — original V3.4 palettes, guide content and chapter reader.
- `v36.js`, `v36.css` — simplified navigation, focused dashboard, compact guide filters and single-chapter reading mode.
- `v37.js`, `v37.css` — visual Face & Skin hub, researched product examples and guide chat.
- `v38.js`, `v38.css` — secure AI bridge, dynamic product research and the original customization controls.
- `v39.js`, `v39.css` — simplified themes, exact custom accent, dedicated Ask ASCEND page, product continuity and image-led guide reader.
- `api/health.js`, `api/chat.js` — optional Vercel-compatible server functions for live AI and web product research.
- `docs/PRODUCT-RESEARCH.md` — source notes and selection rationale for example products and educational content.
- `docs/V3.7-CHANGELOG.md` — V3.7 release summary.
- `docs/V3.8-CHANGELOG.md` — V3.8 release summary.
- `docs/V3.8-TECHNICAL.md` — live AI deployment, API security, privacy and setup instructions.
- `docs/V3.9-CHANGELOG.md` — V3.9 release summary and test notes.
- `docs/PHOTO-ANALYSIS-ARCHITECTURE.md` — future feature notes and privacy considerations.
- `docs/TEST-CHECKLIST.md` — manual acceptance checklist.
- `docs/V3.6-CHANGELOG.md` — release summary.

## Ask ASCEND and product research

- Without a configured server function, the assistant uses greeting responses and reviewed guide answers only. It clearly displays Guide Mode and does not pretend to be a live AI model.
- When deployed with the included server functions and a private `OPENAI_API_KEY`, Ask ASCEND uses the OpenAI Responses API. Product-intent messages trigger current web research and source citations.
- Chat history is session-only and is not written to `localStorage`. In live mode, recent chat messages are sent to OpenAI through the site server for processing.
- Dynamic product cards are shown only when the exact product page appears in the response citations. Unverified prices and images are omitted.
- The existing V3.7 researched examples remain visible in their guide sections; they are separate from live chat product discovery.
- Read `docs/PRODUCT-RESEARCH.md` for the source notes on those examples and `docs/V3.8-TECHNICAL.md` for the live integration details.

## Data and privacy

- The application continues to use `localStorage` under `ascend-progress-v1`.
- V3.7 does not replace the V3.4 data model or storage key.
- Preferences, selected interests, Main Focus, guide step progress, bookmarks, recent guides, last-opened chapter and routines remain local to this browser.
- Existing JSON backups remain compatible because the underlying data structure is preserved.
- No account, analytics or photo upload is included. Live AI is optional and requires a separately deployed server function plus a private API key. The key is never stored in the browser or repository.
- Existing remote editorial images and web fonts elsewhere in the application may require an internet connection; the core navigation and local data do not depend on them.

## Health and wellbeing content

Guides provide general educational information, not diagnoses or personalized medical advice. Content should remain age-appropriate and non-judgmental. For persistent, painful or worrying symptoms, ask a trusted adult and a qualified healthcare professional.

## Compatibility

ASCEND 3.9 remains a vanilla-JavaScript application with no frontend build step. Static hosting such as GitHub Pages supports the local workspace and Guide Mode. Live AI and dynamic product search require the included Node server functions; see `docs/V3.8-TECHNICAL.md`. This ZIP workflow does not modify any GitHub repository or branch.
