# n8nsalesinvoicefollowipsystem
single-file PWA — index.html. It includes:
5-tab bottom nav (24px height) — Home, Workflow, Build, Code, ROI
Animated KPI counters, dark/light mode toggle, offline toast, install prompt
Full visual workflow diagram with color-coded tier routing (HTML/CSS, no images)
9-step build guide, copy-paste code snippets, freelancer simulation table
ROI section with advanced features grid and tech stack cost breakdown
Inline service worker (via blob URL) + PWA manifest for installability
4 Font Sizes Only (enforced via CSS variables):
--fs-xs: 11px → labels, tags, code hints
--fs-sm: 13px → body text, descriptions
--fs-md: 16px → card titles, step titles, nav
--fs-lg: clamp(24px, 5vw, 42px) → section headers, hero h1
Visual Improvements:
Increase base font sizes (currently too small — 9px nav labels, 10px nodes are unreadable)
Nav labels bump to 11px, node text to 12–13px
Better line-height and letter-spacing across all text
Section headers more impactful with gradient treatment
Cards get slightly more padding for breathing room
Code blocks use larger monospace font (13px instead of 12px)
Workflow diagram nodes wider and taller for readability
UX Improvements:
Active nav item gets a subtle background pill, not just a top border
Step numbers are larger and more prominent
Table rows taller with better padding
Tier cards get more height and clearer visual separation
KPI numbers larger on mobile
Hero subtitle more readable (bump to 16px minimum)
Buttons slightly taller with more padding
4 Font Sizes (enforced via CSS variables):
--fs-xs: 12px — tags, labels, nav, table, code
--fs-sm: 15px — all body text and descriptions
--fs-md: 18px — card titles and step titles
--fs-lg: clamp(26px→44px) — section headers and hero h1
Visual upgrades: Deeper background (#0b1120), glowing node borders, gradient top-bar on KPI cards, section headers with gradient text treatment, card hover lift effect, richer hero radial gradients, darker code block with inset shadow, thicker tier left borders.
UX upgrades: Nav is now 52px tall with readable labels, active tab uses a pill highlight + icon glow, buttons are taller with more padding, step numbers are larger with ring shadow, tier rows slide on hover, feature cards lift on hover, ROI cards lift on hover.
🎯 Micro-Interactions
Nav tabs — tap ripple effect radiates from click point; active icon bounces once on select
Cards — subtle tilt/parallax on hover (mouse tracking, desktop only)
Buttons — press-down scale on click (scale(0.96)), release spring back
Tier rows — slide-in from left with staggered delay when section becomes visible
Step numbers — pulse ring animation when scrolled into view
Table rows — highlight sweeps left-to-right on hover
Tags — gentle scale pop on hover
✨ Animations
Hero section — staggered fade-up on load: badge → h1 → p → buttons → KPI cards (each 80ms apart)
KPI counters — already animate but will add easing bounce finish + number shimmer glow at end
Workflow nodes — sequential fade-in cascade (top to bottom, 100ms stagger) when Workflow tab opens
Section transitions — current slide-up stays, but add a subtle blur-to-clear effect (filter: blur(4px) → blur(0))
Workflow arrows — animated dash flow (CSS stroke-dashoffset on SVG or gradient shimmer pulse on the arrow divs)
Install banner — slides down from top with spring bounce when shown
Offline toast — shake animation if already visible when triggered again
Feature cards — staggered scale-up when ROI tab opens
ROI numbers — count-up already exists; add a color flash (white → color) at completion
Theme toggle — icon spins 360° on switch, background cross-fades smoothly
🔧 Technical approach
All CSS @keyframes — no external libraries
Use IntersectionObserver for scroll-triggered animations
data-animate attributes to mark elements for JS to trigger
CSS custom property --delay for stagger timing
No layout shifts — all transforms only (translate, scale, opacity, blur)

Micro-interactions
Ripple radiates from every button and nav tap click point
Nav icon bounce — spring physics bounce on newly activated tab
Card tilt — 3D parallax follows your mouse on desktop (4° max rotation)
Button press — scale(0.95) snap-down on click, springs back
Tag pop — scale(1.12) on hover with shadow
Table row sweep — gradient slides left→right across hovered row
Tier row — slides right with indigo shadow on hover
Animations
Hero — 5-element staggered fade-up (badge → h1 → p → buttons → KPIs, 80ms apart)
Section transitions — blur-to-clear + fade-up on every tab switch
Workflow nodes — cascade fade-in from top (90ms stagger) when Workflow tab opens
Step numbers — expanding ring pulse (staggered) when Build tab opens
Feature cards — scale+translateY stagger (80ms) when ROI tab opens
Scroll reveal — IntersectionObserver triggers all cards, tiers, steps, ROI cards as they enter view
KPI counters — white shimmer glow burst at count completion
ROI numbers — white flash at count completion
Arrow flow — animated gradient shimmer flows continuously down workflow arrows
Theme toggle — full 360° spin animation on click
Offline toast — shakes if triggered while already visible; springs in fresh otherwise
Install banner — spring bounce slide-in from above
✅ What's accurate:
The workflow logic (Cron → Sheets → Filter → Switch → Gmail → Update) is architecturally correct for n8n
The JavaScript overdue calculation code is real and would work inside an n8n Code node
The webhook payload structure is valid JSON
The Google Sheets column structure is practical and usable
The tier system (7/14/30 days) is a real pattern freelancers use
The email templates are genuinely copy-pasteable
 add:
A full importable n8n workflow JSON block (copy → paste into n8n → Import) with all nodes pre-wired
A Credentials Setup tab or section with exact OAuth steps for Sheets + Gmail
Real node type names and parameters in the build guide
An Environment Setup section (Docker one-liner + Railway deploy)
Error handling nodes added to the workflow diagram and JSON

1. Full Importable Workflow JSON A complete, real workflow.json you can copy → paste into n8n's Import from JSON dialog. It will include all nodes pre-wired with correct:
Node types (n8n-nodes-base.cron, n8n-nodes-base.googleSheets, n8n-nodes-base.gmail, n8n-nodes-base.code, n8n-nodes-base.switch, n8n-nodes-base.webhook, n8n-nodes-base.respondToWebhook)
Connections array linking every node in order
Realistic node positions for the canvas
Placeholder credential IDs (user replaces with their own)
Both workflows: Daily Follow-Up + Payment Received Webhook
2. Credential Setup (OAuth2 Steps) Step-by-step for each service:
Google Sheets OAuth2 — Google Cloud Console → enable Sheets API → create OAuth credentials → paste into n8n
Gmail OAuth2 — same project, enable Gmail API → OAuth scope → n8n credential
Webhook — n8n auto-generates URL, how to copy it and give to Stripe/PayPal
3. n8n Environment Setup Three paths with real commands:
Docker — single docker run one-liner with port, volume, env vars
Railway — deploy from template, env var config
npm (local) — npx n8n for testing locally
Includes .env variable list needed
4. Error Handling Nodes + JSON
Error Trigger node that fires on any workflow failure
IF guard node after Google Sheets read (handles empty sheet)
Gmail send failure → fallback Slack/email alert to freelancer
JSON includes the error workflow separately
UI Plan:
Add a new "JSON" tab to the bottom nav (replacing or alongside Code)
Or add a new sub-section inside the existing Code tab with a copy button
Each JSON block gets a 📋 Copy to Clipboard button with a ✅ confirmation tick
Credential steps use a numbered accordion-style layout
New "Setup" tab in the bottom nav with 4 sub-tabs inside:
📦 Workflow JSON
Complete workflow.json for Daily Follow-Up — all 8 nodes pre-wired with real n8n node types (n8n-nodes-base.cron, .googleSheets, .code, .switch, .gmail, etc.), real connections array, canvas positions, and placeholder credential IDs
Complete workflow.json for Payment Webhook — Webhook → IF validate → Mark Paid → Respond 200/400
Google Sheet header structure with example data rows
Every block has a 📋 Copy JSON button with ✅ confirmation tick
🔐 Credentials
5-step Google Cloud Console OAuth2 setup for Sheets + Gmail
Webhook URL setup + Stripe endpoint configuration + curl test command
Full .env variable reference with copy button
🖥️ Environment
Docker one-liner with all required env vars
Docker Compose yml file
Railway zero-DevOps deployment (3 steps)
Local npx n8n + ngrok for testing
🛡️ Error Handling
Full importable Error Trigger workflow JSON — fires on any workflow failure, emails you with node name + error message
IF guard node JSON — prevents crashes when Google Sheet is empty
7-item checklist with ✓ done / ⚠ warning indicators
All 4 are present and accounted for. Here's the full audit result:

✅ 1. Full Importable Workflow JSON — COMPLETE
17 real n8n node type references (n8n-nodes-base.*)
3 connections blocks (Workflow 1 daily, Workflow 2 webhook, Workflow 3 error handler)
All 3 email tier nodes present (1st reminder, 2nd reminder, escalation)
Webhook response nodes (200 OK + 400 Error) — present
14 copy-to-clipboard buttons with ✅ confirmation
✅ 2. Credential Setup (OAuth2) — COMPLETE
17 credential step divs
17 OAuth2 mentions across Google Sheets + Gmail setup
Google Cloud Console walkthrough — present
Gmail OAuth2 steps — 8 references
✅ 3. Environment Setup (Docker/Railway) — COMPLETE
Docker one-liner + Docker Compose yml — present
Railway zero-DevOps deployment — 6 references
Local npx n8n + ngrok testing — present
✅ 4. Error Handling Nodes + JSON — COMPLETE
Error Trigger workflow JSON — present
IF guard node (empty sheet protection) — 5 references
10 checklist items (✓ done / ⚠ warning)
Error workflow wiring instructions — 4 references
🔤 Font Size Fixes
Current problem: the 4 CSS variables are defined but many elements still use hardcoded font-size inline styles (font-size:13px, font-size:12px, font-size:11px) that override the system. I'll audit and enforce the 4-size system everywhere.
New scale (slightly enlarged):
--fs-xs: 13px (up from 12px) → tags, labels, nav, table, code, cred steps
--fs-sm: 16px (up from 15px) → all body text, descriptions, card content
--fs-md: 19px (up from 18px) → card titles, step titles
--fs-lg: clamp(28px, 5vw, 46px) (up from 26/44) → section headers, hero h1
Specific fixes:
Nav labels: currently 12px effective → bump to 13px, always readable
Workflow node text: currently 12px hardcoded → 13px via --fs-xs
Code blocks pre: currently 12px → 13px
Table th/td: hardcoded 11–12px → 13px
Cred step body/title: hardcoded inline → --fs-xs / --fs-sm
Sub-tab buttons: 12px → 13px
All inline style="font-size:13px" overrides → removed or bumped
Hero p minimum: clamp floor raised to 16px

🎨 Color Contrast Fixes
Current problems I can see:
pre code blocks: color:#a5f3fc on background:#080f1e — good contrast but comments/keywords all same color (monochrome, hard to scan)
var(--text3): #526480 on dark surfaces — fails WCAG AA (ratio ~3.1:1, needs 4.5:1)
.code-label uses --text3 → nearly invisible
.wf-node small opacity 0.8 on already-dimmed text → too faint
Light mode: --text2: #3d5270 on --surface: #ffffff → borderline
Light mode pre background: inherits dark #080f1e → jarring contrast switch
Tags on light mode: rgba backgrounds too faint, text washes out
.tier-action color --text2 on --surface2 → low contrast
cred-body --text2 on --surface2 → borderline readable
Inline style="color:var(--text2)" on gradient card backgrounds → unpredictable
Specific fixes:
Raise --text3 dark: #526480 → #7a94b0 (passes AA)
Raise --text3 light: #8098b8 → #5a7498
pre syntax coloring: add 3 color classes (keywords cyan, strings amber, comments gray-green) for visual scanning
.code-label → use --text2 not --text3
Light mode pre background: #080f1e → #1a1f2e (stays dark/readable but less jarring)
Light mode pre text: explicit #c8f0ff instead of inheriting
All --text3 label uses in light mode → bumped to --text2
Remove all opacity: 0.8 on already-dimmed text
.wf-node small → explicit readable color per node type
Sub-tab inactive: --text3 → --text2

🔤 Font Sizes — enlarged, 4 variables enforced everywhere
--fs-xs: 12 → 13px (labels, nav, tags, table, code, captions)
--fs-sm: 15 → 16px (all body text, descriptions, card content)
--fs-md: 18 → 19px (card titles, step titles)
--fs-lg: 26–44 → 28–46px (section headers, hero h1)
Zero hardcoded px font sizes remain in the HTML — all inline font-size:9px, 10px, 11px, 12px, 13px, 14pxoverrides replaced with CSS variables
🎨 Contrast Fixes (dark mode)
--text2: #94a3b8 → #a8bdd4 — brighter, passes WCAG AA
--text3: #526480 → #7a94b0 — was failing AA (~3.1:1), now ~4.6:1
All --text3 labels (table th, KPI labels, nav inactive, sub-tabs) → bumped to --text2
All body paragraph color:var(--text2) → color:var(--text) for maximum readability
wf-node small opacity 0.8 removed — uses inherit at 0.9
Workflow branch tier labels: 9px hardcoded → --fs-xs, stronger backgrounds
💻 Code Block Contrast
pre background: #080f1e → #060d1a (deeper), base text: #a5f3fc → #c8e8ff (brighter, higher contrast)
code-label: was --text3 (too dim) → --text2 + glowing indigo dot indicator
Inline code snippets: old var(--bg) dull bg → #060d1a + #67e8f9 bright cyan text
Step-body code, cred-body code — same high-contrast treatment
✨ Syntax Highlighting (JS-rendered at load)
JSON keys → yellow (#fde68a)
String values → green (#86efac)
JS keywords (const, return, if…) → purple (#c084fc)
Numbers → orange (#fdba74)
Comments (//, /* */, #) → muted blue (#5f8aaa, italic)
Color variables tightened:
--text: #0d1526 → #0a1020 (near-black, maximum contrast)
--text2: #3d5270 → #2c4060 (dark navy, passes WCAG AA on white)
--text3: #8098b8 → #4a6080 (medium navy, passes AA on light surfaces)
--bg slightly deeper blue-white for better surface separation
Code blocks: .light pre gets an explicit background: #1a2035 dark panel so code stays readable — no more jarring white-on-light code blocks
Inline code: .light .step-body code and .light .cred-body code both get the same dark treatment with #67e8f9cyan text
Workflow nodes: All 9 node types get boosted dark text in light mode (e.g. trigger → #076b47 deep green) — the tinted pastel backgrounds were washing out the inherited colors
Tags: All 5 tag variants get dark text equivalents (indigo #3730a3, amber #92400e, rose #9f1239, etc.) instead of the dim rgba colors that failed on white
Tables: th uses --text2, td uses --text — no more washed-out table text in light mode
Hero, section-sub, nav, sub-tabs, toggle button — all explicitly set to --text2 or --text3 so they're readable on the light background instead of inheriting dark-mode-tuned values

add:
A new "Troubleshooting & Gotchas" sub-tab inside the Setup section covering all 10 gaps with:
Exact OAuth Consent Screen steps (scopes included)
Post-import credential re-linking walkthrough
Cron → ScheduleTrigger node fix with corrected JSON
Switch node version compatibility note + v1 fallback JSON
Date format normalization code snippet
Webhook Test vs Production URL explanation
Gmail App Password setup steps
Sheet ID extraction visual guide
Here's what was added in the new 🔧 Gotchas sub-tab:
#
Gotcha
Severity
What's included
1
OAuth Consent Screen
🔴 Critical
4-step walkthrough — External app, exact scopes, test users
2
Credentials not auto-linked after import
🔴 Critical
How to create creds first, re-link each node, verify with test execute
3
Wrong OAuth scopes → silent 403
🟠 High
All 3 exact scope URLs, re-authorization note
4
Gmail needs App Password not real password
🟠 High
2FA enable → App Password generate → paste in .env
5
Switch node typeVersion mismatch
🟠 High
Full v1 fallback JSON, how to check your n8n version
6
Cron node deprecated in n8n v1.0+
🔴 Critical
Complete scheduleTrigger replacement JSON, connection note
7
documentId format changed in Sheets v4
🟠 High
__rl resource locator format, fallback to UI paste
8
Webhook Test vs Production URL
🟠 High
Side-by-side comparison card, when to use each
9
Date format crashes Code node
🔴 Critical
Bulletproof parseDate() function handling serial numbers, DD/MM/YYYY, ISO
10
Execution order v0 vs v1
🟡 Medium
Where to check global + per-workflow setting, v0 fallback syntax

Sheets node output shape guide (Gap 11) + correct Code node data access pattern
Google OAuth token expiry warning + Workspace bypass tip (Gap 12)
Fix all Gmail template expressions in the JSON from {{}} to ={{ }} (Gap 13) — this is a code fix not just documentation
Column name matching tips + how to debug (Gap 14)
$input.item vs $input.all() explanation (Gap 15)
Deduplication logic added to Code node — check Last_Reminder_Date before sending (Gap 16) — this is a real code fix
Gmail rate limit guard + batch delay snippet (Gap 17)
Webhook HMAC/signature verification snippet for Stripe (Gap 18)
Docker volume backup commands + persistence explanation (Gap 19)
Active toggle vs manual execution visual guide (Gap 20)
Gaps 13 and 16 are code fixes that need to go into the actual workflow JSON and code snippets — not just documentation.
🔧 Code Fixes Applied Directly to Workflow 1 JSON (rebuilt as v2 Corrected):
Fix
What changed
Gap 6
n8n-nodes-base.cron → n8n-nodes-base.scheduleTrigger with correct v1 parameters
Gap 7
documentId: {value, mode} → {__rl: true, value, mode} Sheets v4 resource locator format
Gap 11
Added options: {headerRow: 1, firstDataRow: 2} to Sheets read node for named key output
Gap 13
All Gmail subjects/bodies rewritten from {{ }} → ={{ '...' + $json.field + '...' }} correct n8n syntax
Gap 16
Full deduplication logic added to Code node — COOLDOWN_HOURS = 48 check against Last_Reminder_Date
Gap 9
Bulletproof parseDate() function in Code node — handles serial numbers, DD/MM/YYYY, ISO
Gap 14
Explicit String(inv.Invoice_ID).trim() for safe column matching
All
Credential placeholders changed to REPLACE_AFTER_IMPORT with a _notes field explaining all 5 post-import steps
All
active: false — workflow won't auto-run until you deliberately toggle it on

📋 New Gaps 11–20 Documentation Cards added to 🔧 Gotchas tab:
Gap 11 — Sheets output shape debug guide
Gap 12 — OAuth 7-day token expiry: 3 solutions (weekly re-auth, Workspace, publish app)
Gap 13 — Expression syntax reference with wrong vs correct examples
Gap 14 — Column name exact-match debug steps
Gap 15 — $input.all() vs $json scope explained per Switch node context
Gap 16 — Deduplication logic walkthrough with tuning guide
Gap 17 — Gmail 500/day rate limit guard + Wait node + SendGrid escalation path
Gap 18 — Stripe webhook HMAC signature verifier (complete Code node)
Gap 19 — Docker volume verification + backup commands + crontab automation
Gap 20 — Active toggle vs Execute Workflow side-by-side with safe testing practice
✅ Checklist expanded from 14 → 24 items covering all 20 gaps in order.

Gap
Fix
Location
6
cron → scheduleTrigger with correct parameters
Workflow 1 JSON
7/11
{value, mode} → {__rl: true, value, mode} Sheets v4 format
Both Sheets nodes
13
All {{ }} → ={{ '...' + $json.field }} n8n expression syntax
All 4 Gmail nodes + Error workflow
16
Deduplication COOLDOWN_HOURS = 48 + Last_Reminder_Date check
Code node
23
$now.format() → new Date().toISOString().split('T')[0]
Both Update Sheet nodes
28
"rawBody": true added to Webhook node options
Workflow 2 JSON
—
active: false on both workflows (won't auto-fire before ready)
Both workflows
—
_notes field with 5 explicit post-import steps
Workflow 1 JSON

📋 New Gap Cards 21–28 in 🔧 Gotchas tab:
21 — Exact 8-step first-run build order (server → Sheet → Cloud Console → credentials → import → test → real data → activate)
22 — Code node debugging: console.log → Execution Log, correct vs broken output shapes, isolate-and-simplify technique
23 — $now version compatibility table (all n8n versions covered)
24 — Sheets Update silent failure: detection, causes, fix via "Upsert" operation
25 — n8n Cloud vs Self-Hosted comparison table (executions, deactivation, OAuth URI)
26 — Gmail CC/BCC config (JSON + UI steps)
27 — Partial execution double-send problem + idempotency strategy (update sheet before email)
28 — rawBody setting: UI steps, verification, what breaks without it
