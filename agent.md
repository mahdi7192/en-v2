# `agent.md` — Project Guide & Architecture

## 1. Project Overview
This repository hosts the **15-Minute Daily Conversational English** (`خودآموز آموزش زبان انگلیسی — روزی ۱۵ دقیقه`) web application.

- **Goal:** Teach foundational **Simple Present** and **Present Continuous** conversational structures through spiral, repetition-based Q&A over **40 fixed everyday activities**, followed by optional short readings and simple storybooks.
- **Architecture:** **100% Client-Only Static Web App** (vanilla HTML, CSS, and JavaScript). There is no backend, no database, and no build step (`npm`/bundler not required). Opening `index.html` directly or serving it statically works out of the box.
- **Target Audience & Visual Tone:** Iranian adult & young-adult learners. All character illustrations use a cohesive modern Iranian adult editorial style with modest Islamic attire (men in everyday modern Iranian clothing without skullcaps/robes; women in neat modern Iranian hijab/manteau).

---

## 2. File Structure

| Path | Purpose |
| :--- | :--- |
| `index.html` | Entire application: UI, Duolingo-inspired blue theme, 40-activity dataset (`ACTIVITIES`), 8-unit curriculum (`SECTIONS`), storybooks (`BOOKS_DATA`), 5-second drill engine, direct-link mode, and background image preloader. |
| `sw.js` | Service Worker (`CACHE_NAME = "en-v2-media-v1"`) providing `Cache-First` caching for `images/` and `audio/`, and `Network-First` for HTML navigation. |
| `images/` | 40 borderless portrait JPEG illustrations (`01_Get_up.jpg` … `40_Swim_in_the_pool.jpg`), max width `400px` (`~902 KB` total). |
| `audio/` | Pre-synthesized neural AI MP3 files (`en-US-AvaNeural` via `edge-tts`) for all phrases, questions, answers, common phrases, and stories. |
| `.gitignore` | Excludes `.DS_Store`, `old data/` (source `.pptx` files), and `Archive.zip`. |

---

## 3. Pedagogical & UX Rules (Must Preserve)

1. **40 Fixed Core Activities (`ACTIVITIES` in `index.html`):**
   - Every unit (Units 1–8) reuses the exact same 40 activities (`id: 1..40`) so learners master sentence patterns without cognitive overload from new vocabulary.
   - Each activity defines: `img`, `base`, `iForm`, `youForm`, `ingYou`, `heIng`, `fa`, `time`, `shortTime`, `place`/`placeFa`, `adv`/`advFa`, and `why`/`whyFa`.
2. **Straight Linear Roadmap (`SECTIONS`):**
   - Units 1–8 are arranged in a clean, centered vertical path (no zigzag offsets), followed by an optional supplementary section (`b1` short reading, `b2` storybook).
3. **Full-Screen Focused Lesson Mode (`<dialog id="lessonScreen">`):**
   - Takes `100vw × 100dvh` on both mobile and desktop with zero extra settings or dropdown clutter.
   - **Unit 1 (`kind: "vocab"`):** Listen & repeat only (image, audio button, English phrase, `مشاهده معنی فارسی 文A` toggle, Prev/Next).
   - **Units 2–8 (`kind: "qa"`):** PowerPoint-style Q&A drill:
     1. Question is displayed and spoken automatically.
     2. **`WAIT_SECONDS = 5`** countdown bar gives the learner 5 seconds to answer aloud (clicking the bar reveals the answer immediately).
     3. Answer is revealed and spoken; multi-question units (3–6, 8) chain automatically via `getUnitPairs(unitNum, item)`.
   - **Contextual Common Phrases (`UNIT_COMMON_GROUPS`):** Displayed beside the card on desktop and below it on mobile for Units 2–8, with click-to-speak audio.
4. **Direct Lesson Links (`?lesson=u1` … `u8`, `b1`, `b2` or `#u1` … `#b2`):**
   - Opening a direct link launches `openLesson(node, true)` (`directMode = true`).
   - In `directMode`, the exit button (`#exitLessonBtn`) is hidden, `Esc` dismissal is prevented, and completing the final card displays an in-lesson completion view with a **"مرور مجدد همین درس"** restart button instead of returning to the main roadmap.

---

## 4. Technical Conventions & Media Rules

- **Fonts & BiDi:**
  - Persian UI uses `Vazirmatn` (`dir="rtl"`).
  - English sentences use `Nunito` with `.en { direction: ltr; unicode-bidi: isolate; }`.
- **Image Framing & Preloading:**
  - `.card-photo-box` is locked to `aspect-ratio: 3 / 4` (`width: min(64vw, 240px)`) with `.card-photo-inner { position: absolute; inset: 9px; }` to guarantee zero layout shift before images load.
  - `preloadUpcomingAndAll()` warms the next 4 cards immediately and preloads all remaining images in background batches.
  - Keep any new images **borderless**, `<= 400px` wide, and portrait (`~3:4`).
- **Deterministic Audio Lookup (`audioFileSlug`):**
  - `speak(text)` looks up `./audio/<slug>_<fnv1a32_hex>.mp3` and falls back to `window.speechSynthesis` (`speakFallbackTTS`) if a file is missing or offline-uncached.
  - **Important:** Whenever you add or modify any English string in `ACTIVITIES`, `UNIT_COMMON_GROUPS`, `BOOKS_DATA`, or `getUnitPairs`, generate the corresponding MP3 using the exact same `audioFileSlug(text)` hash (FNV-1a 32-bit + first 36 sanitized chars) with `edge-tts` (`en-US-AvaNeural`, `rate="-4%"`).
- **Service Worker (`sw.js`):**
  - Registered only when `window.location.protocol.startsWith("http")` so `file://` testing works without errors.
  - If you overwrite existing images/audio in-place, increment `CACHE_NAME` in `sw.js` so clients refresh their cache.

---

## 5. Deployment Notes

- Deployed as a static site (e.g., Nginx container via Dokploy).
- If hosting on a `.dev` subdomain behind ArvanCloud (e.g., `en-razavi.ketabdar.dev`), keep **ArvanCloud Cloud Proxy ON** so Edge SSL and routing work reliably for users inside Iran.
