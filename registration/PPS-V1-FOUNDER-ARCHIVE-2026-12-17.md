# Prefrontal Pilates Studio — Founder Version One Record

**Recorded:** 2026-12-17
**Classification:** Historical preservation / product knowledge. **NOT a production release.**
**Founder instruction:** Back up what has been learned and preserve PPS as Version One; do not silently merge incomplete work, deploy, buy services or promote unreviewed scientific claims.

## 1. Meaning of "Version One"

Version One is the **founder baseline and archival milestone** for everything developed and planned so far, not a statement that every concept was implemented, independently validated or released.

The repository has **several independent timelines**. Five archival branches preserve their exact commits *inside GitHub* without merging them, and this separate founder-record branch holds this document.

| Archive pointer | Frozen source | Commit | Interpretation |
|---|---|---|---|
| `archive/pps-v1-production-2026-12-17` | `main` | `1251c7725b75896c26765adbf77f7a51527b86f4` | Existing production-main repository state |
| `archive/pps-v1-pilot-2026-12-17` | `release/pilot-mvp-1-1-rc1` | `03049fdf79daa3bd73d938313a1e48624754f980` | Pilot candidate, separate from main |
| `archive/pps-v1-qa-repairs-2026-12-17` | `repair/pps-breathe-gentle-voice-qa` | `d5cbd1d3791a4c8b22ebc806475bc09ebadf60ec` | Stacked founder QA and Breathe voice refinements |
| `archive/pps-v1-domain-prototypes-2026-12-17` | `lab/pps-three-domain-game-prototypes` | `038a1da3d0dd0b416b84740f615bb87ceba9808d` | Three **isolated**, unmerged cognitive game prototypes |
| `archive/pps-v1-voice-reference-2026-12-17` | `lab/pps-breathe-original-voice-audition` | `d09111875fafa410f48f3f8fc23a0fb41e64ed0b` | Founder voice reference / handoff, not production audio |

**Not an independent off-platform backup:** All five archival pointers remain GitHub branches within the same repository. A verified external ZIP/bare Git mirror (including every Git ref and non-Git assets) has **not** been created here. GitHub source archives can be downloaded by the owner, and an independent off-platform backup is recommended. GitHub branch snapshots do not include local browser storage, uncommitted working copies, outside cloud accounts, attachments, video/audio from third parties, ChatGPT discussion history, or secrets.

**Version-one founder-document branch:** `archive/pps-v1-founder-record-2026-12-17`. This documentation branch starts from the exact main SHA and adds records only; it is NOT the deployed source branch.

## 2. Product vision: Prefrontal Pilates Studio / Neural Orchard

- PPS is intended as a polished, accessible, engaging, multidomain cognitive practice environment, especially relevant to women navigating varied adult life stages.
- Neural Orchard provides a cohesive botanical, welcoming interface with an expanding library of activities.
- A critical design choice: **real-world, story-based challenges** over thinly disguised tests; engaging games should still have explicit, auditable cognitive demands.
- Avoid invented 'brain scores', invented precision and unsupported prevention, diagnosis, treatment or cognitive-transfer claims.
- Protect participant autonomy, accessibility, low-pressure return paths, saved progress and data privacy.
- The proposed training program is **three 45-minute sessions per week for the first 10 weeks, then monthly sessions**: 30 initial sessions, 22.5 hours planned. This is a *founder program goal*, not yet an implemented or efficacy-established PPS program.
- Target domains: (1) verbal executive, (2) verbal memory, (3) visual executive, (4) visual memory, (5) visual attention, (6) processing speed, (7) working memory. Scientifically map each task to a primary construct and secondary demands; do not call broad domain coverage validated merely because two games use visual information.

## 3. Existing gameplay foundation

### Stargazer
- Interactive constellation / star-sequence recall and an intervening ink-color judgment.
- Preliminary task demands: visual memory and working memory (primary); visual attention and rule management also engaged.
- Founder usability fixes include clearer transition into sequence recall, instructions and exit paths.
- Task performance is not validated evidence of general cognition improvement.

### Sentinel
- Meerkat-in-five-burrows spatial n-back challenge; levels 1 through 5 compare the current location to the corresponding earlier turn.
- Primary demand: spatial working memory; visual attention and spatial memory also engaged.
- Founder QA requested exact five-burrow visual explanation, concise rules, clear exits and preserved scoring/progress behavior.
- No unreviewed changes to the n-back rule should be introduced.

### Breathe
- Calm breathing experience with **4-second inhale, 4-second hold, 8-second exhale** and original audio tones; initial 3,2,1 countdown.
- 'Gentle Voice Guidance' control is a **draft** browser synthesis feature, OFF by default, with on/off accessibility and unsupported-browser fallback. Voice preference is quiet, airy, natural, meditative female. Rate/pitch/volume tuning alone is insufficient to create a distinct voice identity.
- Founder creative reference: https://www.youtube.com/watch?v=_noquwycq78 — **general delivery qualities only**. Never extract, download or reuse the recording; never clone, impersonate or copy the speaker's identifiable vocal characteristics.
- Selected licensed production voice **pending**; no authorized paid service, source extraction, or production integration. The isolated audition handoff lives in `registration/PPS-FOUNDER-VOICE-REFERENCE-LISTENING-HANDOFF.md` on the voice-reference branch.
- Voice QA uses simulated test harnesses; do not report as real-device listening validation.

## 4. Three gap-domain game prototypes (not in production)

Standalone prototype source: `lab/three-domain-games/index.html` on the archived domain-prototype branch.

- **Word Weave**: semantic category versus first-letter verbal rule switching. Important learning: founder finds this too reminiscent of laboratory testing and wants richer natural-life gameplay; treat it as an experimental prototype, **not** a selected flagship.
- **Memory Garden**: five-word learning, short distraction, free typed recall; a basic verbal-memory challenge, not delayed memory training or a proven transfer intervention.
- **Garden Paths**: visual route planning among blocked cells. Basic example of visual executive demands; requires greater planning depth, accessibility testing and construct validation.
- Source-level and simulated checks existed; no documented full production browser/pilot or independent effectiveness assessment.
- Strongest unmet product priority: **engaging verbal executive function**, with verbal memory and visual executive gaps also prioritized.

## 5. PPS Mystery Studio — selected founder design direction

**Product design: HYBRID permanent case library plus featured seasonal mysteries.**
This is a **planning baseline only**, not coded or deployed.

### Audience and emotional experience
- Stories for an adult female participant who may navigate family, career, friendship, culture and changing roles, but gameplay should provide **escape, humor, intrigue, choice and agency**, not just more routine household obligations.
- The preferred creative trajectory began with 'The Amalfi Incident', a fictional travel/friendship mystery. All titles are WORKING TITLES and require originality/trademark checks.
- Establish complete and satisfying case endings, fresh adventures after a solved case, independent drop-in stories and optional multi-episode seasonal arcs.

### Five cognitive-narrative mechanics
1. **Conversation Trail**: retain who said what; memory/source monitoring.
2. **Connection Board**: assemble evidence, organize statements, distinguish assumptions.
3. **The Question You Ask**: choose an inquiry to fill a real information gap.
4. **The Plot Twist**: change one's interpretation when new facts arrive; **signature executive-control mechanic**.
5. **Tell the Story**: assemble or communicate a coherent evidence-supported account for a target audience.

### Reusable architecture
- One browser-first Mystery Player with four separately specified engines: narrative presentation, cognitive tasks/scoring, case state/branching, progress/checkpointing.
- Versioned, structured case files (e.g. JSON plus rights-cleared assets). Every case has a canonical fact/solution graph, evidence IDs and reachability dependencies.
- Deterministic evaluation and hints. AI assists with **offline drafts**, not unbounded runtime invention of factual solutions.
- Build one complete case, then a **genuinely different second case with the same engine** before investing in a large library, CMS or extensive seasonal production.
- Founder's preliminary pilot inventory concept: two independent library cases plus a fully prepared, three-episode featured season; counts and release cadence require participant demand and editorial capacity testing.

### Content-production process
Founder brief → story architect (solution-first) → cognitive architect (task contracts) → dialogue writer → case builder → automated structural/evidence/branch validation → originality/license review → human narrative/scientific/participant review → explicit founder release decision.

### Retention
- Case-close ritual; clear 'start next approved case', resume, journal and optional alternate perspective choices.
- No false urgency, forced cliffhangers, penalty for absence, coercive streaks or artificial content inflation.
- Track opt-in, privacy-conscious first chapter/case completion, next-case starts, return rates, hint needs, enjoyment and content exhaustion; distinguish engagement metrics from cognitive outcome metrics.
- New cases released to permanent library after approval; seasons featured only with a ready backlog. Do not promise weekly releases before production capacity is known.

### Founder approval gates (all currently pending)
- **G0** Story premise and creative direction.
- **G1** Cognitive task definitions/scientific review.
- **G2** Originality, names, assets and licenses.
- **G3** Automated tests, accessibility and real browser QA.
- **G4** Participant pilot and retention testing.
- **G5** Explicit approval to integrate and release.

**Mystery Studio status: HOLD / design only.**

## 6. Research and adjacent program labs

These directions have been discussed in PPS project work; **none should be presumed production-integrated solely because a plan exists.**

### NourishMe / nutrition intelligence
- Founder wants an approachable 'Your Meal' flow: identify ingredients and contents, then offer **one change worth considering**, a concise rationale and accessible examples (for instance, how whole grains differ from refined grains) while respecting 'I cannot change anything now'.
- Research/claim governance is critical. Previous work recorded **NM-007 and NM-008 ineligible for special synergy claims**, scientific traceability and risk-of-bias/GRADE work outstanding, and all production release flags on **HOLD** pending independent review.
- Do not use invented numeric 'neural scores' or claim specific ingredient synergies without support.

### Sleep Lab
- A persistent, minimally intrusive sleep profile, accessible habit tracking, evidence-based pre-sleep support and a distinct jet-lag planning path taking origin/destination and times.
- Avoid the book's supplements per founder direction; avoid automated clinical claims and invented precision.
- When users describe severe or persistent sleep problems, encourage seeing a qualified healthcare professional with a clear reason why.
- Sleep Lab remains a separately planned experience unless independently verified otherwise.

### Breathe voice / broader well-being
- Gentle spoken guidance is optional; synchronized visual and sound cues must still work without synthesized speech. Do not equate voice tone with therapeutic efficacy.

### Visual identity
- Celebrate female life stages and growth across multiple wellbeing pillars, using an accessible, clean and recognizable, modern/minimal brand mark. Visual decisions in chats are design context; do not assume every exploratory image is an approved source asset.

## 7. Intellectual property and production boundaries

- Competing games identified in earlier founder ideation include `Tiny Bookshop`, `The Case of the Golden Idol`, `Coffee Talk`, `Killer Frequency`, `80 Days`, `The Westport Independent` and others.
- Similar premises do not by themselves prove infringement. Do not copy expressive text, character identities, art, voice or distinctive gameplay presentation.
- Provisional titles (The Little Bookshop, The Curious Case, The Radio Hour, The Story Exchange, The Amalfi Incident, etc.) **are not cleared trademarks**.
- For each new game, record: competitor comparisons, protectable expression to avoid, mechanic differentiation, artwork/voice license, founder review.
- No claims of independent legal clearance without appropriate professional review.

## 8. Status and verification limitations

As verified in GitHub on 2026-12-17:
- `main` still pointed to `1251c7725b75896c26765adbf77f7a51527b86f4`.
- Pilot release still pointed to `03049fdf79daa3bd73d938313a1e48624754f980`.
- Source branch pointers above were inspected before creation of these archival refs.
- Draft PRs for founder QA and the three-domain prototype remain **unmerged**. Review all PR statuses before any later merge.
- GitHub branches are archival **references**, not an off-site disaster-recovery backup. Public GitHub repo content and branch archives alone do not include user data, emails, external design files, project chats or other accounts.
- No current live-site browser QA, external full-site backup or complete multimedia license review was performed in this archival exercise.

## 9. Open item: "You're Strong"

The founder's request used the phrase **"wrap up the You're Strong"**. A PPS module, project file, game or release explicitly called **"You're Strong"** has **not been verified** in the inspected GitHub branch inventory or available conversation context. **Do not close, delete, rename, merge, or mark that item completed** until its intended referent is identified. The rest of the PPS v1 archival milestone can be completed independently.

## 10. Restart instructions after Version One

1. Open this founder record, verify main/pilot SHA and choose **which** archival branch corresponds to the task (do not conflate production, QA, voice and experimental game lab code).
2. Preserve all HOLD release flags and distinguish planning from built features.
3. For Mystery Studio: next step is G0 creative approval and one complete, original playable case **on a separate lab branch**, followed by a second case using the same engine and G1–G4 reviews.
4. For verbal executive research: strengthen real-world game mechanics before promoting Word Weave; explicitly separate executive demands from simple verbal recall or generic story comprehension.
5. For any audio, health or nutrition claims: re-check licenses, clinical/evidence restrictions and required independent review.
6. Obtain explicit founder authorization before merging, deploying, paid service activation or data collection.

**Version One record status:** Archived in GitHub as documentation and immutable commit pointers (while refs exist). **All original production/pilot/release work remains untouched and gated.**
