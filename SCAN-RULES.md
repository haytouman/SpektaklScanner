# Spektakl Scanner — scan rules

## Purpose
Fix real problems for real visitors. Help the business, not sell Spektakl.

## Objectivity
- Every point in the score is a yes/no check with the evidence we read on the live site (text, link, element).
- If nothing is wrong on a criterion, there is no finding. A good site gets a high score and the verdict "no redesign needed".
- Never score what we could not read. Unverifiable checks are excluded and the coverage % is shown next to the score.
- Never count a blocked scan, a missing tool or a timeout against the business.
- No finding is added to make the case for a redesign. Green (70+) = fixes only, no redesign proposed — unless one whole family scores 0: that is structural, not fixable with small corrections.
- Presence is not usability: checking that information exists is not enough; we also measure how it feels to use on a phone (family « Confort mobile »).
- Google rating, review count and awards come from public sources (Google, Michelin, Gault&Millau), named in the report.

## Self-critical checks (mandatory before scoring)
- Re-check every "missing" finding on the live page at true phone width (375 px), after scrolling to load lazy content.
- A button counts as visible only if it is on top at its on-screen position (not inside a closed menu or behind a modal).
- Dynamic blocks (reviews, maps, booking widgets) are scored only after they load: wait, scroll them into view, and accept cookies in a clean session. A block that did not load for the scan is excluded, never reported as broken (correction: Maison de Bacon reviews block, wrongly flagged on 11 Dec. 2026).
- Do not trust summaries from a secondary model or tool: confirm in the DOM or on a screenshot.
- List, per site, what the scan may have got wrong.
- Corrections are published, not hidden (e.g. La Cafetière Fêlée 41 → 53 after finding the text menu; Maison de Bacon 86 → 74 and Ultimate Provence 72 → 67 after adding « Confort mobile »; Maison de Bacon 74 → 83 after removing the reviews-block finding).
- Our own concepts are measured with the same checks. They failed « Texte lisible » at first (12 px labels): fixed to 14 px before scoring.

## Rubric v2 (weights parked for approval)
Act now 25 · Proof 20 · Readable offer 15 · First screen 15 · Mobile comfort 20 · Google & AI 15 · Speed 10.

Mobile comfort (measured in a 390 × 844 frame, after lazy load):
- Book / call reachable after scrolling (on top at its position, at 35 % and 60 % of the page)
- The place shows before words (photo or video ≥ 50 % of the first screen)
- Readable text (≤ 20 % of text elements under 14 px)
- Easy to tap (≥ 50 % of links and buttons ≥ 44 px high)
- Compact (≤ 8 screens)
- Clear top (fixed bars ≤ 15 % of the screen, no blocking window)
Thresholds are proposals, parked with the weights.
Bands: red < 40 · amber 40–69 · green ≥ 70.

## Building the after (concepts)
- Photos that are low resolution or not up to standard (under ~800 px wide, square crops from social media): never stretch them full screen.
  Crop and zoom on the subject, place the photo over the top ~2/3 of the screen at full brightness, fade it into a light grey background (#ECECE9), and set the text in black below.
  Upscale at most 2×, with light sharpening, and ask the business for the originals.
- High-quality photos and videos: full screen, with a soft gradient only behind the text. Never darken the whole photo.
- Text over a busy photo (e.g. menus): grey out only the text area, with a gradient towards the top.
- Videos with text burned in: play only the part without text.
- Leave space between the photo and the text block; keep the title at the same height from one slide to the next.
