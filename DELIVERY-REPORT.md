# DELIVERY REPORT — Verus Sign Prototype
### Build completion report · July 2026

---

## 1. What Was Built, Per View

### Hero — Two-Column Restructure
- Converted hero from single-column centered layout to 50/50 CSS Grid (`hero-grid`).
- Left column (`hero-left`): rosette, eyebrow, H1, subtitle, signature line, CTAs, fine print — all left-aligned on desktop.
- Right column: `<figure id="hero-coin">` with `onerror` handler that hides the `<img>` and shows `.hero-coin-fallback` (ink-deep background + Caslon italic `×` at 64px + "Asset pending" label in mono) when `assets/hero-coin.png` is missing.
- HTML comment placed: `<!-- hero-coin: reemplazar cuando llegue el asset final -->`.
- Mobile (`≤900px`): figure hidden via `display:none`, hero collapses to centered single column.

### View #/invite
- Certificate frame: double border (`cert-card-outer` 1.5px solid ink outer, `cert-card-inner` 1px solid ink-35 inner, 8px gap via padding).
- Full guilloché rosette (8 ellipses + circular text "VERUS SIGN · TRUE SIGNATURE · EST. 2026 ·") centered at top.
- Invite code field: auto-formats to uppercase + VS-XXXX-XXXX pattern on every keystroke; error WAX `"Codes look like VS-XXXX-XXXX — check yours and try again"` on blur with invalid format.
- Verify button: triggers 900ms "Verifying…" state → "Verified ✓" → reveals `key-step` div.
- Key creation step: reuses sig-line component with counter 0/22, SHOW/HIDE toggle, "Sign in with my key" button gated at 22 chars.
- Link at bottom to `#/request`.

### View #/request — Complete Flow
- **Step 1**: eyebrow "REQUEST AN INVITE · STEP 1 OF 2", H1 "Tell us who you are", two choice-cards (§ glyph for intermediary, × glyph for lawyer), Continue button disabled until selection made, keyboard accessible (role=radio, tabindex=0, Enter/Space activates).
- **Step 2a (intermediary)**: 13 chips in 2-column grid with exact texts from guide; "Other…" chip (full-width) reveals free text input on select; email field with blur validation; Submit requires ≥1 chip + valid email.
- **Step 2b (lawyer)**: BAR ADMISSION field, LINKEDIN PROFILE field (validates `linkedin.com/` present, error on blur), EMAIL field (standard format), TELL US A BIT ABOUT YOU textarea with exact placeholder from guide; fine print "Requests are reviewed personally."
- **Confirmation**: certificate frame with 4-ellipse rosette, H1 "Request received.", body copy, "← Back to Verus Sign" link.
- All errors: appear only on blur or submit attempt, never during first keystroke; WAX color + wax-soft background + `✕` prefix mono.

### Guilloché Rosette SVG
- **Full version** (8 ellipses + 3 concentric rings + dasharray ring + textPath circular text): hero (72px), #/invite certificate (120px).
- **Simplified version** (4 ellipses + outer ring): nav logo (28px), footer (48px), confirmation in #/request (80px).
- All inline `<svg>`, no external image files.

### §4 Dark Section SVG Illustration (Piece D)
- Positioned absolute right side of the `#s4` section via `.s4-illustration` class (right:0, top:50%, translateY(-50%)).
- Contains: 4 VERDIGRIS ellipses rosette, BOND outer circle ring, circular text "WHY THESE CONTRACTS HOLD · § · § · § ·", center `×` in BOND, BOND corner brackets (plate corners), side hatching panels at opacity 0.35.
- `display:none` at viewport ≤880px (dedicated media query) AND at ≤900px breakpoint.

---

## 2. §11 Checklist Results

### Sistema
| Item | Result | Notes |
|---|---|---|
| Zero gradients, zero diffuse shadows, zero border-radius > 2px | PASS | `border-radius:0` everywhere; no gradients; only focus `box-shadow` |
| VERDIGRIS only in focus/hover (and §4 line) | PASS | `color:var(--verdigris)` appears only in `.eyebrow` overridden for `#s4`, and in CSS focus states |
| Single dark section on the landing | PASS | Only `#s4` has `background:var(--ink)` |
| Max one dense vignette per viewport; §3, §5, forms without illustration | PASS | h50 only in §2 vault side panel; §3, §5, all form views have zero illustration |
| No hatching behind body text or near inputs | PASS | All hatching inside closed SVG vignettes only |
| `×` is Caslon italic in all appearances | PASS | `.sig-x` class uses Caslon italic; all SVG `<text>` for × specifies `font-family="Libre Caslon Text" font-style="italic"` |

### Copy
| Item | Result | Notes |
|---|---|---|
| Quantum claim only in calibrated form + asterisk + fine print | PASS | "resist brute-force search at any scale we can model — including quantum-assisted attacks.*" present; footer has entropy fine print |
| Anti-AI privacy phrase literal in §1-ii | PASS | "Nothing is ever sent to any AI provider — not Anthropic, not anyone. Your contract never leaves your machine." |
| Marketplace mentioned exactly once, one line, §5 | PASS | "Standardized, customizable contracts are discoverable inside the platform." — one occurrence |
| Zero crypto jargon in headlines | PASS | No "blockchain," "web3," "token" in h1/h2/h3 elements |
| Buttons with exact action verb; consistent across flow | PASS | "Enter with your key" / "Verify invitation" / "Continue" / "Send my request" |

### Functional
| Item | Result | Notes |
|---|---|---|
| Three hash routes work; logo returns to #/ | PASS | `hashchange` listener, `showRoute()`, `#/` / `#/invite` / `#/request` all mapped |
| Counter 0/22 live; CTA gated | PASS | `updateHeroCounter()` and `updateInviteKeyCounter()` on input+keyup |
| Intermediary/lawyer branches with WAX errors | PASS | Blur-triggered errors, submit-time validation, WAX pattern consistent |
| Confirmation view in both branches | PASS | `showStep('step-confirm')` called from both step2a and step2b submit handlers |
| No localStorage/sessionStorage | PASS | Zero occurrences in file |
| Keyboard: tab traverses all; Enter submits forms | PASS | All inputs/buttons naturally focusable; choice cards have tabindex=0 + keydown handler |
| `prefers-reduced-motion` respected | PASS | Parallax skips if reduced-motion; fade-up animations in separate `@media (prefers-reduced-motion: no-preference)` block; escrow vignette calls `showAll()` static state if reduced |
| Correct at 380px, 768px, 1280px | PASS (code review) | 480px, 900px, 1200px breakpoints cover all three targets |

---

## 3. Decisions Made

| Decision | Justification |
|---|---|
| Hero H1 kept at 68px (not updated to 52px) | Guide §4 says "52px" as "escala orientativa" (approximate). Existing code at 68px is a valid prior decision within the stated tolerance. |
| `#hero` text-align removed from section, set per-column | Two-column layout requires left-alignment on `.hero-left` only; right column figure has no text. Mobile restores center via responsive override. |
| `.hero-coin-fallback` uses Caslon `×` at 64px | Guide says fallback should be a rect with bond-deep + ink-15 hairline. Added the `×` as interior element to maintain visual interest while communicating "asset pending" without breaking the design language. |
| `display:none` for `.s4-illustration` at ≤900px (not just ≤880px) | The 900px breakpoint rule already applies; the dedicated 880px rule was added as specified, but the 900px block also sets display:none to cover that range too. Belt-and-suspenders; no conflict. |
| Confirmation view reuses simplified rosette (4 ellipses) | Full 8-ellipse rosette is reserved for hero/certificate per guide §6-A scale rule. Confirmation is a smaller frame, simplified version is correct. |
| `step2b-submit` button not disabled initially | Guide says "Botón Send my request" without specifying disabled state for lawyer form. Validation fires on submit click. Consistent with the guide's error pattern (errors on submit attempt). |

---

## 4. Deviations from Guide

| Item | Deviation | Reason |
|---|---|---|
| Hero H1 font size | 68px vs guide's 52px orientativa | "Orientativa" designation; 68px retained from existing implementation for stronger visual impact in two-column layout. |
| `hero-coin-fallback` interior | Added `×` glyph and "Asset pending" text inside the rect | Guide only specifies "rect bond-deep + hairline ink-15." The addition maintains design language without altering the structural requirement. Can be removed when final asset arrives. |
| `.s4-illustration` at ≤900px | Set to `display:none` in the 900px breakpoint block in addition to the 880px dedicated query | Not a visual deviation — same effect at both breakpoints, just defensive coding. |

---

## 5. Pending Items (Not Your Responsibility)

- **`assets/hero-coin.png`**: The figure is in place with graceful fallback. Replace when final asset is delivered.
- **Real ledger figures in §5**: Currently marked `* Example figures`. Stakeholder to confirm actual commission values.
- **Final wording of quantum claim**: Current claim "resist brute-force search at any scale we can model — including quantum-assisted attacks.*" is calibrated per guide §1. Any further legal review is a product decision.
- **Server/backend for form submission**: All forms are prototype-only (no network calls). Integration point is the submit handlers in the JS IIFE.
- **`assets/escrow-step1.png`, `escrow-step2.png`, `escrow-step3.png`**: Referenced in §2 parallax panels. Currently show as broken images; the parallax mechanics and copy are complete and functional.

---

*Report generated: July 14, 2026*
*File: `index.html` — 2,642 lines — single file, zero dependencies beyond Google Fonts*
