# Lovable Build Brief – MetaboFit Prototype

*Lesson: [01-prototype-from-a-brief](../../03-ai-rapid-prototyping/01-prototype-from-a-brief.md) · Contract: [prototype-contract.md](prototype-contract.md)*

> **Update:** The prototype was built with Claude Code instead of Lovable: [app/index.html](app/index.html). This brief remains the specification it implements (same screens, states and sample content; Markus extended to a full week, issue I-5).

**How to use:** Paste the prompts **one step at a time** into Lovable. After each step, check the result against the "Check" line, fill in the change log at the bottom, and only then continue. Do not ask for "make it look professional" or a broad polish pass.

---

## Step 0: Ask for a plan first (no code yet)

```
I'm building a research prototype (not a real product) called MetaboFit. Before writing any code, read this brief and reply with: (1) your understanding of the user and the task, (2) the list of screens and how they connect, (3) any questions where the brief is ambiguous. Do not build yet.

PRODUCT: MetaboFit helps adults who were recently diagnosed with a lifestyle-related condition (PCOS, hypothyroidism, fatty liver, type 2 diabetes/prediabetes, obesity) turn "change your diet and exercise" into a weekly plan that fits their condition, home cuisine, budget and cooking time. It adapts after check-ins and explains each suggestion with an official source. It is lifestyle support, NOT medical advice; the doctor stays in charge.

USER: Someone diagnosed in the last months who feels overwhelmed by conflicting advice online.

ONE JOURNEY TO TEST: Welcome → safety questions → profile → loading → 7-day plan → open a meal and read "Why this?" → swap a meal → day-3 check-in → see the adapted plan and "what changed and why" → reminder card for the next blood test.

ALL AI IS SIMULATED with pre-written content (I will provide it). No backend, no login, no database; keep everything in front-end state. Mobile-first (390px wide), also usable on desktop.

OUT OF SCOPE (do not add): food photo scanning, calorie counting, weight charts, dashboards, streaks, badges, social features, chat, login, payments, groceries ordering, settings pages, onboarding carousels, testimonials, made-up statistics.
```
**Check:** Its screen list matches the contract's 12 views and adds nothing. Answer its questions using the contract.

## Step 1: Structure, flow and labels

```
Build the screen structure and navigation for the journey only, with simple layout and real labels (no lorem ipsum):
1 Welcome: title "MetaboFit", one-sentence purpose, a box "What MetaboFit does / does not do" (does: weekly meal & movement plan, adapts to your check-ins, explains why with sources; does not: diagnose, change medication, interpret lab values, replace your doctor). Button "Start setup".
2 Safety questions (one screen): pregnant or breastfeeding (yes/no); age 18+ (yes/no); taking medication for your condition (no / yes + free text name); 5 yes/no questions under the heading "A few questions about eating" (placeholder text: "Screening question 1–5 – final questions chosen with our clinician"). 
3 Profile: condition(s) as multi-select chips (PCOS, Hypothyroidism, Fatty liver (MASLD), Type 2 diabetes / Prediabetes, Obesity); height and weight marked "optional"; activity level (low/medium/high); injuries or pain (free text, optional); home cuisine (Turkish, Indian, German, Other); diet (no restriction, vegetarian, vegan, halal, vegetarian on weekdays); allergies (chips: nuts, gluten, lactose, egg, other); weekly food budget (€); cooking time per meal (15/30/45 min). Required fields show an inline error if empty.
4 Loading: "Building your week…" with progress text.
5 Week plan.
6 Meal detail.
7 Swap sheet.
8 Check-in.
9 Adapted plan.
10 Reminder card (on the plan screen).
11 Safety stop screen.
12 Error screen.
Add a persistent small badge at the top: "Prototype – AI responses are simulated". Add a footer on every screen: "Not medical advice. In an emergency call 112."
```
**Check:** Click through all screens. Required-field errors appear. No extra pages.

## Step 2: Week plan + "Why this?" with real content

```
Fill the week plan and meal detail with the content I paste below for profile "Aylin". Week plan: 7 day tabs (Mon–Sun); each day shows Breakfast, Lunch, Dinner, Snack and one Movement item, each with a "Why this?" link. A second tab "Shopping list" groups ingredients by category with an estimated weekly total. Meal detail shows: name, time, cost estimate, ingredients, short steps, and a "Why this?" panel with: (a) a plain-language reason for THIS user, (b) "What the guideline says" as a paraphrase, (c) source name + link that opens in a new tab, (d) a small tag "Simulated explanation". If a meal has no source, show the "No source found" variant text instead. Never show calorie numbers.
[PASTE "Sample content – Aylin" from below]
```
**Check:** Every meal has a reason. The no-source variant appears on the snack. No calories anywhere.

## Step 3: Swap and safety-blocked option

```
On meal detail add "Swap meal". It opens a bottom sheet with 3 alternatives (content below). One alternative contains walnuts and must appear greyed out with a lock icon and the text "Not shown for you: contains nuts (your allergy)". [Use the "Swap options" content.] After choosing, the plan updates and shows a small confirmation "Swapped. Your shopping list was updated."
```
**Check:** The blocked option can't be selected and uses an icon + text, not colour alone.

## Step 4: Day-3 check-in and adaptation

```
Add a "Day 3 check-in" button on Wednesday. Check-in screen: for each of today's meals "Followed / Partly / Skipped"; energy 1–5 (labelled "very low" to "very good"); steps (number, optional); "What got in the way?" chips (no time to cook, didn't like it, too expensive, ate with family/friends, felt unwell, other); a question "Did you have any of these today? chest pain, fainting, severe dizziness, very high or very low blood sugar reading" (yes/no). No weight or calorie fields.
If red-flag = yes → show the Safety stop screen (content below) and do NOT show a plan.
Otherwise → show the Adapted plan for Thu–Sun with changed items highlighted (icon + "Changed" label) and a card "What changed and why" with the content below. Each change has its own "Why?" link.
```
**Check:** Both branches work. The adapted plan clearly shows what changed.

## Step 5: Remaining states + facilitator panel

```
Add:
- Safety stop screen variants: (1) pregnancy/breastfeeding, (2) under 18, (3) screening answers ≥2 yes, (4) red-flag symptom. Content below. Each has "Back" and, for red flags, "Call 112" prominently.
- Medication notice: if medication name contains "levothyroxine" or "L-Thyroxin", show a dismissible notice on the week plan (content below).
- Error screen: "We couldn't build your plan right now." Buttons: "Try again" and "Use a basic plan for my condition" (opens the same plan WITHOUT Why-this links).
- Empty reminder card when no test date: "Add the date of your next blood test or doctor visit, so we can remind you." with a date input.
- Hidden facilitator panel (open with keyboard shortcut Shift+F or a tiny "⋯" in the corner): switch profile (Aylin / Markus), toggle "Comparison mode" (hides all Why this? links and the adaptation card), "Trigger generation error".
```
**Check:** Every state is reachable from the facilitator panel or the flow.

## Step 6: Accessibility and layout fixes only

```
Without changing content or adding features: ensure WCAG AA contrast, visible labels on all inputs, visible keyboard focus, logical tab order, touch targets at least 44px, and that every status uses icon + text not colour alone. Check at 390px and 1280px widths. List what you changed.
```

---

## Sample content

> All people and data are **fictional**. Guideline text is **paraphrased**, so check the wording against the source before research. Prices are rough estimates.

### Profile "Aylin" (default)
29 · PCOS · no medication · Turkish home cooking · vegetarian on weekdays · nut allergy · budget €60/week · 30 min cooking · activity low · knee pain when running · next blood test: [date 8 weeks ahead]

### Week plan – Aylin

| Day | Breakfast | Lunch | Dinner | Snack | Movement |
|---|---|---|---|---|---|
| Mon | Menemen (eggs, tomato, pepper) + wholegrain bread | Mercimek çorbası (red lentil soup) + shepherd salad | Zeytinyağlı taze fasulye (green beans in olive oil) + bulgur pilavı + yoghurt | Apple + a few pumpkin seeds | 25-min brisk walk |
| Tue | Yoghurt with oats and berries | Leftover lentil soup + wholegrain bread | Nohutlu ıspanak (spinach with chickpeas) + rice | Cucumber + ayran | 20-min bodyweight strength (no jumping) |
| Wed | Wholegrain bread, white cheese, tomato, cucumber, olives | Kısır (bulgur salad) with chickpeas | Mercimek köftesi (lentil-bulgur patties) + green salad + yoghurt dip | Orange | 25-min brisk walk |
| Thu | Menemen + wholegrain bread | Leftover kısır | Imam bayıldı-style baked aubergine + bulgur | Ayran + carrot sticks | Rest / gentle stretching 10 min |
| Fri | Yoghurt with oats and berries | Red lentil and vegetable soup | Kuru fasulye (white bean stew) + rice + pickles | Apple | 20-min bodyweight strength |
| Sat | Family breakfast: eggs, cheese, olives, tomatoes, wholegrain bread | Grilled chicken + çoban salata + bulgur | Vegetable güveç (oven stew) + yoghurt | Seasonal fruit | 40-min walk with family |
| Sun | Simit swapped for wholegrain bread + cheese + egg | Leftover güveç | Fish (oven-baked) + salad + potatoes | Yoghurt | Rest |

**Shopping list estimate:** ~€52–58 for the week (simulated).

### "Why this?" explanations – Aylin (5 examples)

| Meal | Why for you (plain language) | What the guideline says (paraphrase) | Source |
|---|---|---|---|
| Mercimek çorbası | Lentils fill you up and are cheap, and this is a soup you already know how to cook. It fits your budget and 30-minute limit. | Healthy eating should be mostly plant-based, including legumes and whole grains. | [DGE Ernährungskreis 2024](https://www.dge.de/fileadmin/dok/gesunde-ernaehrung/ernaehrungsempfehlung/kreis/Infoblatt-DGE-Ernaehrungskreis-2024.pdf) |
| Bulgur pilavı (instead of white rice) | Bulgur is a whole grain from your home cuisine. Swapping it in for some meals is an easy change. | Same as above: prefer whole-grain cereal products. | DGE 2024 (as above) |
| Overall week | There is no single "PCOS diet". This plan uses food you like, so it's easier to keep going. | Healthy lifestyle is central to PCOS care. No specific diet is recommended over others; choose an approach you can sustain. | [International PCOS Guideline 2023](https://pubmed.ncbi.nlm.nih.gov/37580314/) |
| 25-min brisk walk | Walking avoids running, which hurts your knee, and builds a regular habit. | Physical activity is part of PCOS lifestyle care. [TEAM: add WHO physical-activity guideline link + paraphrase] | [International PCOS Guideline 2023](https://pubmed.ncbi.nlm.nih.gov/37580314/) |
| Snack: apple + pumpkin seeds | **No source found:** "We couldn't find an official source for this specific suggestion. It's a general idea; you can swap it." | — | — |

### Swap options (for Wed dinner, mercimek köftesi)
1. Nohutlu bulgur pilavı + cacık (15 min) · 2. Vegetable menemen + salad (15 min) · 3. 🔒 *Walnut-stuffed peppers* — "Not shown for you: contains nuts (your allergy)".

### Day-3 check-in (scripted participant input for the facilitator)
Breakfast followed, lunch followed, dinner skipped; energy 2; 3,100 steps; "no time to cook".

### "What changed and why" (adaptation card)
- **Thu & Fri dinners → 15-minute versions** (lentil soup from a Sunday batch, quick bean salad). *Why:* you said cooking time got in the way, so we cut dinner time in half.
- **Sunday: "Batch-cook" added** (big pot of mercimek çorbası, 40 min, covers 3 meals). *Why:* cooking once saves weekday evenings.
- **Walk split into 2 × 12 minutes** (after lunch and dinner). *Why:* low energy and few steps. Shorter walks are easier to start.
- **Nothing was made stricter.** *Why:* skipping a meal is not a reason to eat less on other days.

### Safety stop texts
- **Pregnancy / breastfeeding:** "MetaboFit isn't designed for pregnancy or breastfeeding, because nutrition needs change a lot. Please talk to your doctor or midwife about what's right for you."
- **Under 18:** "MetaboFit is for adults. Please talk to your doctor about support for young people."
- **Eating screening (≥2 yes):** "Thank you for answering honestly. Some of your answers suggest a structured meal plan might not be the right first step. Many people find it helpful to talk to their doctor or a specialist first. [Link: BZgA eating disorder help – TEAM to verify link]" *No plan is shown.*
- **Red flag:** "Please don't wait. These symptoms need a doctor. **Call 112** in an emergency, or contact your doctor today. Your plan is paused."

### Medication notice (levothyroxine)
"You mentioned levothyroxine. Food, coffee, calcium and iron can affect how it's absorbed. **Keep taking it exactly as your doctor or pharmacist told you.** If you're unsure how this plan's breakfast timing fits, ask them." [Source: [Wiesner et al. 2021](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8002057/)]

### Profile "Markus" (switchable, tests A4)
47 · prediabetes + fatty liver (MASLD) · no medication · German cuisine · no restriction · no allergies · €70/week · 30 min · activity low.
Sample days: **Mon** Haferflocken with berries and quark · Linseneintopf · Vollkornbrot with quark, cucumber, radish · walk 25 min. **Tue** Wholegrain roll + egg · leftover Linseneintopf · Ofengemüse with chicken breast · walk 25 min.
"Why this?" for the plan: "For fatty liver, the first step is usually a healthier diet, more movement and **avoiding alcohol**. Even a 5% weight loss can help the liver. This plan doesn't count calories; it focuses on meals you'll keep eating." [Source: [JAMA MASLD review – PubMed 41212550](https://pubmed.ncbi.nlm.nih.gov/41212550/)]

---

## Change log (fill after each step)

| Step | Request | Observed result | Accepted / edited / rejected | Unresolved issue |
|---|---|---|---|---|
| 0 |  |  |  |  |
| 1 |  |  |  |  |
| 2 |  |  |  |  |

**Generated-interface defaults to remove if Lovable adds them:** invented metrics ("87% success rate"), testimonials, streaks/badges, extra nav items (Community, Settings, Pro), generic "Get started" without a task, happy-path-only flows, AI text without a source tag.
