# UX Iteration Log – Simulated user ↔ designer loop

*Module 03 prototype · Run on 2026-12-11 · Prototype: [app/index.html](app/index.html)*

> ⚠️ **Synthetic evidence (S).** "Aylin" is an AI persona based on Persona A (the Overwhelmed Searcher). Her feedback is a **rehearsal**, not user research. Use it to fix obvious usability problems before real sessions. Never quote it as user evidence, and never count it towards G4 or H1–H3.

## Setup

| Role | Brief |
|---|---|
| **Aylin (simulated user)** | 29, PCOS diagnosed 3 months ago, Turkish home cooking, vegetarian on weekdays, nut allergy, knee pain, €60/week, 30 min to cook. Overwhelmed by conflicting advice, not tech-savvy, anxious about calories and weight. Looked at the screens (headless screenshots) and thought aloud. Did not edit anything. |
| **UI/UX designer agent** | Senior designer for sleek mobile apps (iOS HIG and Material 3). Replied to Aylin in plain language, changed the prototype, and checked their own changes with screenshots and a JS smoke test. |
| **QA agent** | Final check of all MVP features, the facilitator panel, guardrails and JS errors (iOS + Android). |

**Hard constraints given to the designer:**
- Keep every MVP feature F1–F17, the safety flows, the "Simulated" labels, the facilitator panel and the deep links.
- No calories, weight charts, streaks or badges.
- WCAG AA, 44 px touch targets, one self-contained file.

**Flow:** 3 rounds of *Aylin → designer*. Each round, Aylin first reacted to the designer's last message, then raised new issues.

## Round 1

### Aylin → designer

> I went through the whole app once, in order, the way I would on my sofa this week. Everything is below. Short version: the food is exactly my food, and that surprised me in a good way. What slowed me down was how things are arranged and a few rough spots, not what the app actually gives me.

**Overall:** Mostly relieved, a bit lost in places. The welcome screen calmed me down straight away: "What it doesn't do: diagnose, change medication" is what I needed after months of Instagram fads. Then I saw Mercimek çorbası, menemen and kısır on my week and thought "okay, someone actually gets me." Every meal has a source, and the explainer says "no single PCOS diet". That is the first thing I've read that doesn't sound like a fad. Then it wobbled. The safety page has "Screening question 1, 2, 3" with strange little commas between them, so it felt broken right at the moment I was meant to trust it. On the profile, height and weight are the first boxes I see, and my stomach tightened a bit even though they say optional. On the plan, everything useful apart from the meals is hidden at the bottom of a long scroll. To swap a meal I have to open the recipe first and scroll down. Edit profile, save and the doctor check-up card are all under the five meal rows, and I only found them by scrolling down. It feels made for me in content, but not yet quick in layout.

**What works for me:**
- Welcome screen with 'What it does / What it doesn't do' plus 'Your doctor stays in charge'. That's the opposite of a diet fad, and I trusted it immediately.
- The meals are real Turkish home food I already cook, vegetarian on weekdays, and the prices per portion fit my €60 a week.
- 'Why this?' explains it for ME ('fits your €60 budget, a dish you already know') and then names a real source, DGE / International PCOS Guideline. That's what I couldn't get from Google.
- Swap sheet: the walnut dish is crossed out with 'contains nuts (your allergy)'. Seeing it filtered out makes me feel safe, I don't have to check every recipe myself.
- Condition explainer: 'No single PCOS diet', 'whatever your body size', 'No calorie or weight targets'. I actually exhaled reading that.
- The shopping list grouped by aisle, with an estimated total of €52–58, is really practical.
- Movement says 'bodyweight strength (no jumping)' and walks, so my knee is respected.

| # | Severity | Screen | Issue | Why it matters to me |
|---|---|---|---|---|
| 1 | high | Safety questions (gate) | Under 'A few questions about eating' there are five rows that literally say 'Screening question 1…5' plus a note 'Placeholder questions', and a stray comma ',' shows up under each row (looks like a code bug: the list is joined with commas). I have no idea what I'm answering Yes/No to. | This is the page that's supposed to decide if the app is safe for me. Unlabeled questions and random commas make it look broken and unprofessional exactly where I need to trust it most. I would probably just tap 'No' five times without reading, or close the app. |
| 2 | high | Plan (Your week) | The important actions are buried. 'Edit profile', 'Save or print week' and the 'Next blood test or doctor visit' card are all below the five meal rows, so you only see them after a long scroll. Swapping a meal isn't on the plan at all: I have to tap a meal, scroll past ingredients, steps and the explanation, and only then find 'Swap meal' at the very bottom. Also, tapping the meal name and tapping 'Why this?' open the same page, so two buttons do the same thing. | Swapping is the thing I'd do most, e.g. 'I don't feel like beans tonight'. I have 30 minutes, I don't want to dig. On Instagram or a banking app the main actions are right there. I'd love a swap icon right on each meal row, and save/edit easy to reach at the top or in a bottom bar. |
| 3 | medium | Profile / Edit profile | Height (cm) and Weight (kg) are the very first input boxes, right after the diagnosis, before anything about my food. They're marked 'optional', but they come first and look big. | Weight talk makes me anxious. The explainer later says 'no calorie or weight targets', so why ask it so prominently? I'd move it to the very end, collapsed under 'Optional: body details' with one line saying why you'd ever use it. Or leave it out completely. The things I care about (cuisine, vegetarian on weekdays, nut allergy, budget, 30 min) should come first. |
| 4 | medium | Plan (Your week) | The top of the plan is crowded and a bit 'prototype-y': a grey line 'Aylin, 29 · PCOS · Turkish home cooking (fictional)', then a big green explainer card, then Plan/Shopping list tabs, then the day chips. 'Sun' is cut off at the right edge. Today's meals only start about halfway down the screen. Nothing tells me which day is today. The movement for the day sits under the snack and I didn't even see it on first view. | When I open the app I want to see 'what do I eat today' at a glance. Right now I see three layers of navigation first. A clear 'Today' header with the day's meals and walk first, and the explainer as something smaller (maybe a one-time card I can dismiss), would feel calmer. |
| 5 | low | Meal detail and 'Why this?' / Check-up card | A few smaller trust and clarity things. The orange 'Simulated explanation' tag next to 'Why this?' made me wonder if the explanation is made up. Several meals say 'Steps are not included in this prototype', which feels unfinished. The 'Foods you never want to see' field is hidden near the end of a long form, and I didn't realize I could exclude aubergine there. The check-up card offers 'Add to my calendar (.ics)', and I don't know what .ics means. | I don't know tech words like .ics. I'd just say 'Add to my phone calendar'. And for a health app, any hint of 'fake' or 'missing' near medical-ish text makes me doubt the whole thing. I'd rather the sources look really solid and every meal have steps, because I'm not a confident cook with new recipes. |

*Quote:* "Okay, mercimek çorbası, menemen, kısır, this is literally my mum's kitchen, I love that. But wait, what is 'Screening question 1'? Am I supposed to know? And why are there little commas everywhere... is it broken? And where do I swap dinner? Oh, I have to open the recipe and scroll all the way down. Hmm."

### Designer → Aylin

> Hi Aylin, thank you. This was exactly the feedback I needed. The food was right and the layout made you work too hard, so I didn't touch the content. This round I only changed the layout and the rough spots.
> 
> The safety page comes first because you were right: it looked broken just when it needed to look trustworthy. The commas really were a code bug, and they're gone. The five "Screening question" rows now ask real, plain questions. They're based on a short questionnaire doctors already use to spot eating difficulties. Above them it says why we ask and that there are no wrong answers. The questions are also grouped into two calm cards, "About you" and "About eating", so you can see what you're answering.
> 
> Your week now opens like an app you'd use every day. At the top is a simple Mon–Sun strip where all seven days fit, and Monday is labelled "Today". Below it is a big "Today / Monday" heading with what the day costs. Your meals come straight after that. Every meal row has its own "Swap" button, so "no beans tonight" is now one tap. The movement for the day has its own card with a walking icon, so it doesn't hide under the snack anymore. The "What PCOS means for your food" card is now a slim link below your meals, not a big green block at the top. I also removed the grey "Aylin, 29…" line.
> 
> Everything you had to scroll for is now one tap away. "Save" sits in the top right corner. A bottom bar has Week, Shopping, Check-up and Profile, so editing your profile and your doctor card are always reachable.
> 
> I also removed the double button. Tapping a meal opens the recipe. Inside the recipe, a small "Why this? ↓" chip jumps to the explanation, and "Swap this meal" stays pinned at the bottom of the screen. Every meal now has short steps, including leftovers and simple snacks.
> 
> On the profile, your food comes first: cuisine, how you eat, allergies and then "Foods you never want to see". That field now says what it does: "We quietly replace any meal that contains them." Height and weight are now at the very end, folded away under "Optional: body details". It says plainly that you can skip it and that MetaboFit never sets weight or calorie targets.
> 
> The calendar button now says "Add to my phone calendar", and the source under "Why this?" looks like a proper reference card labelled "Official source".
> 
> Where I pushed back: the "Simulated explanation" label has to stay. In this test the explanations are written by our team, not by the real system, and being honest about that is part of what makes the rest trustworthy. So I kept the words and made the label calm and neutral instead of a warning orange. Its job now is to be honest, not to make you doubt.
> 
> I'd love to hear whether swapping and finding your day now feel quick.

**Changes made:**

| Addresses | Change | Screens |
|---|---|---|
| Issue 1 (high): unlabeled screening questions and stray commas | Fixed the stray commas (the list was never joined) and replaced 'Screening question 1–5' and the 'Placeholder questions' note with five plain-language questions adapted from the SCOFF screening questionnaire. The stop rule is unchanged (2 or more 'yes' answers show the eating-concern stop screen). The screen now has two grouped cards, 'About you' and 'About eating', plus a gentle line explaining why the questions are asked. A note in the code says the final wording still needs clinician review. | gate |
| Issue 2 (high): swapping buried; two buttons doing the same thing | Each meal row on the plan now has its own 'Swap' button (icon and label, 44 px), which opens the existing swap sheet with the blocked options and reasons. Removed the duplicate 'Why this?' pill from the rows. In the recipe, a 'Why this? ↓' chip jumps to the explanation, and 'Swap this meal' is pinned to the bottom of the screen. Focus returns to the row's Swap button after the sheet closes. | plan, meal, why, swap |
| Issue 2 (high): edit profile, save and check-up hidden below the meals | Added a bottom tab bar to the plan: Week, Shopping, Check-up and Profile (Profile opens edit profile). It has iOS and Material-style active states. A 'Save' action sits in the top bar and opens the existing save/print/download sheet. The check-up card now has its own tab, and the #shot=checkup deep link opens it. | plan, shop, checkup, save |
| Issue 4 (medium): crowded plan top, no 'today', Sunday cut off, movement unseen | Rebuilt the top of the plan. Removed the grey persona line, the large explainer card and the Plan/Shopping segmented control. The day strip is now a 7-column grid, so Sunday is no longer cut off, and Monday carries a 'Today' label with matching screen-reader text. Then comes a 'TODAY / Monday' heading with the day's food cost, the meals card, and a separate Movement card with an icon. The condition explainer is now a slim link row below the meals. | plan |
| Issue 3 (medium): weight and height first; Issue 5: dislikes field hard to find | Reordered the profile into Your health → Your food (cuisine, diet, allergies, 'Foods you never want to see' with a helper line) → Your everyday (budget, cooking time, activity, injuries). Height and weight moved into a collapsed 'Optional: body details' section that says they can be skipped and that MetaboFit never sets weight or calorie targets. The same layout is used for edit profile. | profile, edit |
| Issue 5 (low): missing steps feel unfinished | Added recipe steps for every meal in both plans, including swaps and check-in adaptations (checked by a script: 0 missing). Leftovers and no-cook snacks get sensible short steps. Removed the 'Steps are not included in this prototype' text. | meal |
| Issue 5 (low): .ics jargon; trust in sources and the simulated tag | Changed '.ics' to 'Add to my phone calendar' (now the primary button) and made 'Change date' a link. The 'Why this?' source is now an 'Official source' card. The 'Simulated explanation' tag kept its text but changed from warning orange to a neutral grey. Links inside cards are no longer default blue. | checkup, why, explainer |
| Polish and robustness found during verification | Replaced scrollIntoView with a scroll helper that only scrolls inside the app screen. Before, jumping to 'Why this?' or to a form error shifted the whole phone frame off screen. | why, gate/profile/checkin error states |

**Declined (and why):**
- **Remove or hide the 'Simulated explanation' tag, because it makes the explanation look made up:** It's a hard constraint of this research prototype: the explanations are pre-written for the test, and the label keeps the study honest. I kept the words, made them neutral rather than alarming, and made the official source look solid.
- **Leave height and weight out completely:** I chose the softer option you also suggested: the fields are collapsed at the very end and clearly optional. Dropping them entirely is a product decision for the team, so I'm flagging it here rather than deciding alone.

**Questions for Aylin:**
- With 'Swap' on every meal row, did you ever still feel you needed to open the recipe first, or is one tap enough?
- Does the bottom bar (Week, Shopping, Check-up, Profile) match where you'd look for things, or would you name any tab differently?
- On the safety page, do the new eating questions feel okay to answer, or does any wording (for example the weight-loss question) feel uncomfortable?
- Now that height and weight are folded away at the end, would you open that section at all, or should we drop it?

*Designer's self-check:* I backed up the file to /private/tmp/claude-501/s/758269229874/scratchpad/ux-loop/backup-round-1.html. I screenshotted 24 deep-link variants, including iOS and Android, Markus, check-in, all four stop screens, error, loading and adapted, to /private/tmp/claude-501/s/758269229874/scratchpad/ux-loop/round-1/designer-*.png. I looked at the plan, gate, meal, why, swap, profile, edit (Android), shop and check-up screenshots. With Chrome logging on, every view ran with 0 'Uncaught' errors. A scripted click-through on a scratch copy passed 20 of 20 checks: swap from a row opens the sheet with the blocked option and adds the 'Swapped' tag; day change; Shopping and Check-up tabs; saving a date shows the calendar button; save sheet opens and closes; recipe steps and pinned swap; the 'Why this?' jump; Profile tab opens edit profile; adding aubergine as a dislike rebuilds the plan with 'Replaced: you don't eat aubergine'; the gate has no stray commas and shows the real questions. Every meal now has steps (0 missing). The facilitator panel, Shift+F, shot(), the check-in toggle, the badge, the footer and the 'Simulated explanation' tags are all unchanged. Known leftovers: the 'Mon / Today' day chip is a bit tight at 10 px for the 'Today' label. On edit profile, the 44 px 'Change safety answers' link makes that intro line look a little tall. 'Today' is fixed to Monday, a prototype assumption. The new screening wording still needs clinician review.

## Round 2

### Aylin → designer

> Hi, thank you. This feels like a different app. I'll go through your changes one by one.
> 
> Safety page: much better. The commas are gone, and "About you" and "About eating" with the line "There are no wrong answers" make it feel like someone thought about me. It doesn't look broken anymore. It looks careful.
> 
> Week screen: this is what I wanted. I open it, see "Today, Monday", my four meals and a Swap button next to each one. Menemen, mercimek çorbası, taze fasulye: that's my kitchen. All seven days fit now, so Sunday isn't cut off. The walking card with the little icon is easy to see. "About €5.30 for the day" is nice and calm. It doesn't feel like a diet app.
> 
> Swap: yes, it's one tap now, and it's quick. The sheet shows the walnut peppers crossed out with "contains nuts (your allergy)", which I really like because it shows the app remembers me.
> 
> Recipe: steps are there now, the "Why this? ↓" chip works, and the green "Swap this meal" bar at the bottom is clear. "Cook a double portion for Tuesday" is exactly the kind of tip I need. The "Official source: DGE Ernährungskreis 2024" card looks solid. The grey "Simulated explanation" label doesn't bother me anymore. I understand why it stays. One thing: on the "About your diagnosis" page the label is still orange and the source is still a small underlined link. It looks like that page didn't get the update.
> 
> Profile: food first, then the rest. That feels right. "We quietly replace any meal that contains them" says exactly what the field does.
> 
> Check-up: "Add to my phone calendar" is clear now. More on that below.
> 
> Your questions:
> 1) One tap is enough. I only opened the recipe when I wanted to cook, not to swap. But after I swap, I'd like a way to go back (see issues).
> 2) Week, Shopping, Check-up, Profile: yes, that's where I'd look. My only small doubt: I'd expect "Save" to be something I tap once to save my week, not a menu with print and download. Maybe "Save or share"?
> 3) The questions are okay to answer because of the line above them. "Do you make yourself sick…" is very direct and I paused for a second, but I get why it's asked. The weight-loss question is fine for me. I'd just like the "More than 6 kg" part to feel less like a number test. Something like "a lot of weight without trying" might feel softer. I'm not a doctor, though.
> 4) Honestly, I would not open "Optional: body details". If the plan works without it and you never set weight targets, I don't see why it's there. It just reminds me of the scale. I'd drop it, unless you tell me in that section what it actually changes for me.

**Overall:** Relieved, and close to "I'd actually use this on Sunday evening to plan my week." The week screen and swapping now feel quick and made for me: Turkish food, no nuts, walking instead of running. What's left are small trust and polish things, not real blockers. I want to be able to undo a swap, the check-up date feels odd, and one page still looks older than the rest.

**Answers to the designer's questions:** 1) One tap on Swap is enough. I only open the recipe to cook, not to swap. What I'm missing is an undo afterwards. 2) The bottom bar matches where I'd look. Maybe rename "Save" to "Save or share", because it opens print and download options. 3) The eating questions are okay because of the "no wrong answers" line. "Make yourself sick" is very direct but understandable. The weight-loss question with "more than 6 kg" feels a bit like a number test, so softer wording might help (needs a doctor's check). 4) I would not open the body details section. Drop it, or say in one line what it changes for me.

**What works for me:**
- The week screen opens on 'Today / Monday' with my meals right away. It's the first thing I want to see.
- A Swap button on every meal row: changing tonight's dinner takes one tap.
- The swap sheet shows the walnut dish crossed out with 'contains nuts (your allergy)', so I know it remembers my allergy.
- The safety page is now calm and grouped, and 'There are no wrong answers' takes the pressure off.
- Recipe steps are short and practical, for example 'Cook a double portion for Tuesday'.
- The 'Official source: DGE Ernährungskreis 2024' card looks trustworthy, and the grey 'Simulated explanation' label no longer scares me.
- On the profile my food comes first, and the dislikes field explains what it does.
- The bottom tab bar means I never have to scroll to find my profile or check-up.
- 'Add to my phone calendar' is plain language now.

| # | Severity | Screen | Issue | Why it matters to me |
|---|---|---|---|---|
| 1 | medium | swap / plan | Once I pick a swap there's no way back. The message only says 'Swapped. Your shopping list was updated.' I don't see an Undo button, and the original meal isn't one of the options in the swap sheet. If I swap the menemen by mistake, or change my mind, I can't get it back. | I'll tap things quickly on the bus. If I can't undo, I get nervous about tapping Swap at all, and then the best feature becomes scary. An 'Undo' in the message, or a 'Keep original' option in the sheet, would fix it. |
| 2 | medium | checkup | The card says 'Blood test on 1 Jan 2027'. I never entered that date, and it's New Year's Day, when no doctor is open. After 'Add to my phone calendar' the message says 'Calendar file downloaded. Open it to add the date', and the small text says 'The file goes straight to your calendar'. So it's still a file I have to find and open. | A made-up date on a health card makes me wonder what else is made up. And I don't know where downloaded files go on my phone. It should either ask me for my date first or say clearly 'example date, tap Change date', and the button should just add it. |
| 3 | low | explainer (About your diagnosis) | This page wasn't updated. The 'Simulated explanation' label is still orange, and the source is still a small underlined link with a lone ↗ on its own line, not the 'Official source' card from 'Why this?'. | This is the page that's supposed to explain my condition. If it looks less finished than the recipe page, it feels less trustworthy, and the orange label makes me doubt it again. |
| 4 | low | profile | 'Optional: body details' (height and weight) is still there, even folded away. Nothing says what it would change about my plan. | If it doesn't change anything for me, it's just a scale hiding in my profile. I'd rather it was gone. If it has to stay, tell me what it does for me in one line. |
| 5 | low | plan | The 'Not medical advice. In an emergency call 112.' line sits under the bottom tab bar, so the tab bar isn't at the very bottom like in my other apps. The Movement card is half cut off behind the tab bar. Also, the first option in the swap sheet has an orange outline that looks pre-selected. | Small things, but they make it feel a bit less like a real app. The orange outline made me think the app had already picked a swap for me. |

*Quote:* "Okay, menemen, mercimek, taze fasulye, and a Swap button right there. This is my week. I just don't want to lose my menemen forever if I tap the wrong thing."

### Designer → Aylin

> Hi Aylin, thank you. "I just don't want to lose my menemen forever" was the most useful sentence you gave me, so I started there.
> 
> Undo: after a swap, the message now has an Undo button. One tap puts your original meal back and says "Back to Menemen…". If you open Swap again later, the first option in the sheet is "Keep the original: …" in a dashed outline, so you can get it back even after the message is gone. Your menemen is never lost.
> 
> Check-up date: you were right. 1 January was a date our test setup made up, and that doesn't belong on a health card. Now the Check-up tab starts empty and asks for "Date of your appointment". After you save it, the card says "The date you entered" above your date, with Change date right underneath. About the calendar: on a phone, the button hands the date to your calendar app and your phone asks you to confirm. It won't stay a file you have to go looking for. I rewrote the text so it describes that step: "Your phone asks you to confirm, then the date and these questions are in your calendar." A web prototype can't add to your calendar without that one confirm tap, and I'd rather be honest about it.
> 
> About your diagnosis: this page now matches the recipe page. The "Simulated explanation" label is grey, and every source is the same "Official source" card. When we have no source, it still says "No source found" and then shows the general DGE card. I also used the same card on the check-up page.
> 
> Bottom bar: the tab bar now sits at the very bottom, like in your other apps, and the "Not medical advice / 112" line is a slim line just above it. The swap sheet no longer opens with a highlighted first option, so nothing looks pre-picked. "Save" is now "Save or share", and the sheet is called "Save or share your week", as you suggested.
> 
> Body details: here I'm pushing back a little. Height and weight are an optional part of the agreed MVP, so I can't remove them on my own. I did what you asked for in the second case: the section is now called "Optional: portion sizes" and says in one line what it changes: "we use height and weight only to size your portions. Leave it empty and you get standard portions." It also promises we never show your weight back to you and never set weight or calorie targets. It stays folded away. Whether to drop it completely is a decision for the team, and I've passed it on.
> 
> Weight-loss question: I softened it to "Have you lost a lot of weight in the last 3 months, for example more than 6 kg?" I didn't use "without trying", because that would change what the screening question measures. The final wording still needs our clinician's check.
> 
> Next time, could you try making a swap on purpose and then undoing it, and tell me whether it feels safe enough to tap quickly on the bus?

**Changes made:**

| Addresses | Change | Screens |
|---|---|---|
| Issue 1 (medium): no way back after a swap | After a swap, the message now has an Undo button (44 px) that restores the previous meal. Re-opening the swap sheet on a swapped meal shows 'Keep the original: <meal>' as the first option, in a dashed outline. Both return focus to that row's Swap button. | plan, swap |
| Issue 5: orange outline looked like a pre-picked swap | The swap sheet and the save sheet now focus their heading instead of the first option, so no option looks pre-selected. | swap, save |
| Issue 5: footer under the tab bar, tab bar not at the bottom | Moved the tab bar to the very bottom with the home indicator. The 'Not medical advice / 112' footer is a slim line just above the tab bar, and it still sits at the bottom on screens without tabs. The mobile breakpoint uses safe-area padding. | plan, shop, checkup |
| Issue 2 (medium): made-up New Year's date; calendar still felt like a file | The check-up card no longer shows a made-up date. The #shot=checkup deep link opens the empty 'Date of your appointment' form (Save date is now the primary button). The new &date=set parameter shows a filled card on a working weekday, never 1 January. The filled card shows 'The date you entered', the full weekday and date, and Change date right under it. The calendar text and the message now describe the phone's confirm step instead of a file. | checkup |
| Issue 3 (low): explainer looked older than the rest | Added a shared srcCard() helper, used for the 'Official source' card in 'Why this?', the condition explainer (including the 'No source found' fallback to DGE) and the check-up background. The explainer's 'Simulated explanation' tags are now the neutral grey version. | explainer, why, checkup |
| Aylin's answer to question 2 | Renamed the top-bar action to 'Save or share' (no-wrap text, on iOS the icon is hidden so it fits) and the sheet title to 'Save or share your week'. | plan, shop, checkup, save |
| Issue 4 (low): body details with no stated purpose (partial; see declined) | Renamed 'Optional: body details' to 'Optional: portion sizes' and added a one-line explanation of what it changes (portion sizing only, standard portions if left empty, weight never shown back, no targets). | profile, edit |
| Aylin's answer to question 3 | Softened the SCOFF weight question to 'Have you lost a lot of weight in the last 3 months, for example more than 6 kg?' The stop rule is unchanged, and the clinician-review note in the code still applies. | gate |

**Declined (and why):**
- **Drop the height and weight fields completely:** The MVP feature list (F3, a Must) names height and weight as optional profile fields, so removing them is a product decision, not a layout decision. I did the alternative Aylin offered: the section stays folded and says in one line what it changes for her. I've passed the removal question to the team.
- **Reword the weight question as 'a lot of weight without trying':** 'Without trying' changes what the SCOFF screening question measures and could weaken the eating-concern stop rule. I softened the wording but kept the threshold, and the final wording still needs clinician review.
- **Calendar button that adds the date with no file and no extra step:** A web app can only hand over a calendar file. On phones it opens the calendar's add screen and needs one confirm tap. Adding directly would need a native app with calendar permission. I changed the copy so it describes that confirm step.

**Questions for Aylin:**
- Does Undo in the message plus 'Keep the original' in the sheet make you comfortable tapping Swap quickly, or would you still hesitate?
- On the check-up tab, does entering your own appointment date first feel natural, or would you rather skip the date and only see the questions for your doctor?
- With the new 'Optional: portion sizes' line, would you fill it in, leave it empty, or still prefer it gone?

*Designer's self-check:* Backup: /private/tmp/claude-501/s/758269229874/scratchpad/ux-loop/backup-round-2.html.

Screenshots are in /private/tmp/claude-501/s/758269229874/scratchpad/ux-loop/round-2/ (designer-*.png).
- I checked the plan view in both the iOS and Android frames.
- I checked the shop, checkup (empty and &date=set), explainer (Aylin's profile and Markus's, which includes the 'No source found' case), swap and save views.
- I tested Undo, 'Keep the original', the restored state after undo, and the calendar message after saving a date, using scratch test copies (t-*.html in the same ux-loop folder) that click through the flow.

Smoke test: I loaded 26 deep-link variants in headless Chrome with --enable-logging=stderr --v=0, covering every view, all 4 stop screens, markus, dis=aubergine, checkin=1, android and date=set. None produced an 'Uncaught' error.

Known leftovers:
- In headless runs, focus returning to the row's Swap button shows the orange focus ring because the clicks are scripted. On a real tap, :focus-visible should not show it, but I couldn't confirm that headlessly.
- The date picker's placeholder follows the system language (here German 'tt.mm.jjjj').
- One swap alternative, 'Menemen + wholegrain bread', sits very close to the original. That comes from the existing meal data and I didn't change it.

## Round 3

### Aylin → designer

> Hi, thank you, this round feels like you listened. I went through it again.
> 
> Undo and "Keep the original": this was the big one for me and it helped. After a swap the message says "Swapped. Your shopping list was updated." and has Undo right there. The message also doesn't vanish after a few seconds, which matters on the bus because I look away all the time. If I miss it, I can still open Swap and see "Keep the original: Menemen..." first. So yes, I'd tap Swap quickly now. One small thing: the message sits at the very top of the day, above Mon–Sun. If I swap my snack at the bottom, my eyes are down there and the confirmation is up top. The little "Swapped" tag on the row helps, though.
> 
> Check-up date: no more 1 January, thank you. The empty "Date of your appointment" form is clear, and "The date you entered" with Change date underneath feels honest. The calendar text ("Your phone asks you to confirm...") is fine. I know that step from booking doctor appointments online, so it doesn't scare me.
> 
> About your diagnosis page: it now looks like it belongs to the same app. The grey "Simulated explanation" label and the same "Official source" card as the recipe page make it feel calmer. "Regular movement helps, whatever your body size" is a nice line for me.
> 
> Bottom bar: much better. The tabs are at the bottom like Instagram, and the 112 line is small and not in the way. The swap sheet no longer looks like something is already picked.
> 
> "Save or share": the name is good, but there's no share option in the sheet (see issue 1).
> 
> Portion sizes: the new line works for me. "We never show your weight back to you" is exactly the sentence I needed. I'm fine with it staying.
> 
> Weight question: "for example more than 6 kg" is softer, and I understand why you kept the meaning. OK for me.
> 
> Your questions:
> 1) Yes, Undo plus Keep the original is enough. I'd tap Swap without hesitating now.
> 2) Entering the date first is natural if I already have an appointment. But often I don't have one yet. Then the screen only shows an empty date box and the questions for my doctor stay hidden. I'd like to see the questions first and add the date when I have it.
> 3) With the new line I'd probably leave it empty for now and maybe fill it in later. It no longer makes me want to delete the app, so it can stay folded like this.

**Overall:** This is the first round where it feels like an app I'd actually keep on my phone this week. It's calm, nobody talks to me about my weight, my Turkish food is there, and now I can't break my plan by tapping the wrong thing. The trust stuff (sources, "simulated" labels, no calorie targets) feels consistent now. What's left is small: getting my week to the people I cook with, and seeing the doctor questions without a date.

**Answers to the designer's questions:** 1) Yes. Undo in the message plus 'Keep the original' in the sheet makes me comfortable tapping Swap quickly, even on the bus. I'd only hesitate if I missed the message because it's at the top while I'm looking at the bottom of the day.
2) Entering the date first is fine when I have an appointment, but I'd rather see the doctor questions straight away and add the date later. Often I don't have the next appointment yet.
3) I'd leave it empty for now, maybe fill it in later. With the new line ('only to size your portions', 'never show your weight back to you') I don't need it gone anymore. Keep it folded.

**What works for me:**
- Undo in the swap message, plus 'Keep the original' as the first option in the swap sheet. My menemen is safe, so I'd swap without thinking twice.
- The swap message stays until I move on instead of disappearing after a few seconds, which is good when I'm distracted on the bus.
- The check-up card no longer shows a made-up date. 'The date you entered' with 'Change date' right under it is clear, and it rejects past dates with a friendly message.
- The diagnosis page now matches the recipe page: grey 'Simulated explanation' label, the same 'Official source' card and 'No source found' when there isn't one. It feels like one app.
- The tab bar is at the bottom like in my other apps, and the 'Not medical advice / 112' line is small and calm.
- 'Optional: portion sizes' with 'we never show your weight back to you' took away my anxiety about that section.
- 'Save or share your week' and 'MetaboFit doesn't keep your plan' tell me clearly where my data goes.

| # | Severity | Screen | Issue | Why it matters to me |
|---|---|---|---|---|
| 1 | medium | save | The sheet is called 'Save or share your week', but it only offers 'Print or save as PDF' and 'Download as a file'. There's no share option (WhatsApp or the phone's share menu). 'Download as a file' also doesn't tell me what kind of file I get. In the code it's an .html file, which on my phone would end up somewhere in Downloads and I wouldn't know how to open it. | I'd want to send the week or the shopping list to my partner on WhatsApp so they can shop. That's the 'share' I expect when I read the title. 'A file' sounds technical and I'd be afraid of losing it. |
| 2 | medium | checkup | The questions for my doctor only appear after I enter an appointment date. With no date, the tab shows just an empty date box and a Save date button. | Most of the time I don't have the next appointment booked yet, but I still want to read and think about the questions. Right now the tab feels empty and like it wants me to commit to something first. |
| 3 | low | checkup | The three questions for my doctor are fixed. I can't add my own question, like 'my knee hurts when I run, which movement is OK?', and I can't tick the ones I want to ask. | In the doctor's office I forget everything. The questions I worry about most are my own, and the app knows about my knee from my profile but doesn't use it here. |
| 4 | low | plan | The swap confirmation with Undo always appears at the top of the day, above the Mon–Sun tabs, even when I swapped dinner or the snack further down. If I switch to another day, the message and its Undo button disappear. | On a small phone my thumb and eyes are on the row I just changed, so I could miss the Undo. 'Keep the original' saves me, but I'd only find it if I remembered to open Swap again. |
| 5 | low | plan / checkup | The 'Save or share' button in the top bar is the same on every tab. On the Check-up tab it still saves 'your week', not my appointment and questions. | When I'm on Check-up and tap 'Save or share', I'd expect to send the doctor questions, not my meal plan. It's a small mix-up, but it makes me unsure what I'm sharing. |

*Quote:* "Okay, I swapped my menemen, and Undo is right there, and it doesn't disappear on me. Good. Now I'd just like to send this week to my partner on WhatsApp, but where's the share button? It only says download a file. What file?"

### Designer → Aylin

> Hi Aylin, thank you. "My Turkish food is there and nobody talks to me about my weight" was the best thing I've heard this week. Since this was the last round I kept to small fixes and changed nothing big. All five of your points are in, and here's what each one looks like now.
> 
> 1) Sharing. "Save or share" now has a real share option. On the Week tab the first option is "Share the week", which opens your phone's own share menu (WhatsApp, Messages, email). Under it is "Share the shopping list", sent as plain text grouped by aisle, so your partner can read it right in the chat. The file option now says what you get: "Download a copy (.html). Opens in any web browser, also offline." It sits last because most people won't need it. If a phone can't open the share menu, the app copies the text and tells you to paste it into WhatsApp.
> 
> 2) Check-up without a date. The questions for your doctor now come first and are always there. The date is a separate card below, marked "optional", which says: "No appointment yet? That's fine. Add the date once you have one." Once you've added a date, the date card moves to the top and "Add to my phone calendar" is right there.
> 
> 3) Your own questions. Each question now has a tick box, so you can untick the ones you don't want to ask. There's an "Add your own question" box, and you can press Enter or tap Add. The app also uses your profile now. Because you mentioned knee pain, it adds "About my knee pain when running: which kinds of movement are OK for me?" with a small "From your profile" label. Only the ticked questions go into your calendar entry or get shared.
> 
> 4) The swap message now appears right under the row you swapped, for example under your snack. The app also scrolls it into view. If you switch to another day it hides, and when you come back to that day it's there again, with Undo.
> 
> 5) "Save or share" now changes with the tab you're on. On Shopping the sheet says "Share your shopping list" and offers that first. On Check-up it says "Share your doctor questions" and only shares or prints your ticked questions, not your meal plan. The top-bar icon is now a share icon instead of a download arrow.
> 
> One honest limit: this is a prototype, so the share button opens a real share menu, but there's no real partner account behind it. It's plain text, and MetaboFit doesn't keep a copy.

**Changes made:**

| Addresses | Change | Screens |
|---|---|---|
| Issue 1 (medium): no share option, unclear 'file' | The 'Save or share' sheet now lists options as rows with icons. On the Week tab: 'Share the week' (the phone's own share menu: WhatsApp, Messages, email), 'Share the shopping list' (plain text by aisle), 'Print or save as PDF' and 'Download a copy (.html)', which says it opens in any browser, also offline. Sharing uses navigator.share. If that is missing, the text is copied to the clipboard and a message says so. If sharing is cancelled, nothing happens. The first option is marked by a filled icon instead of an outline, so it doesn't look already picked. | save, plan, shop |
| Issue 5 (low): the Check-up tab saved the week instead of the questions | The sheet now depends on the tab. On Shopping it says 'Share your shopping list' and offers the list first. On Check-up it says 'Share your doctor questions' and shares or prints only the ticked questions, with the date if one is set. The top-bar icon is now a share icon instead of a download arrow, which shows on Android. | plan, shop, checkup, save |
| Issue 2 (medium): questions hidden until a date was entered | Reorganised the check-up tab. 'Questions for your doctor' is always shown, first when there is no date ('No appointment needed yet'). The date is a separate card below, marked 'optional' with 'No appointment yet? That's fine.', and Save date is now a secondary button. With a date set, the date card with 'Add to my phone calendar' moves above the questions. New lead text: 'Questions for your doctor, and the date once you have one.' | checkup |
| Issue 3 (low): fixed questions, couldn't add or pick | Each question has a tick box (22 px box, the whole row is a 44 px touch target, visible focus). If the profile lists an injury, a question about it is added with a 'From your profile' label, for Aylin the knee question. There's also an 'Add your own question' field with a visible label, an Add button, Enter support and an empty-input error. Only ticked questions go into the .ics calendar text (properly escaped), the share text and the printout. | checkup |
| Issue 4 (low): the confirmation appeared at the top while her eyes were on the bottom row | The swap and undo message now sits right under the row that was swapped, and the screen scrolls it into view. Switching days hides it; going back to that day shows it again, with Undo still working. Other messages, such as 'downloaded' or 'calendar', stay at the top. New facilitator deep link: #shot=plan&swapped=1. | plan, swap |

**Declined (and why):**
- **Send the week directly to WhatsApp (implied in issue 1):** I used the phone's own share menu instead of a WhatsApp button. It reaches WhatsApp and every other messenger, and it doesn't copy any real app's branding. WhatsApp is only named in a helper line.
- **A shared plan or account for her partner (implied by 'the people I cook with'):** That would mean storing data and building accounts, which this prototype doesn't have. MetaboFit promises not to keep a copy, so sharing stays as plain text the user sends herself.

**Questions for Aylin:**
- When you share with your partner, which would you send more often: the whole week or only the shopping list? Should the Week tab put the shopping list first?
- Is the knee question from your profile helpful, or does it feel like the app is reading too much into what you told it?
- Would you want your own doctor questions to still be there next week, or is it fine that they're gone when you close the app, since MetaboFit doesn't keep data?

*Designer's self-check:* I backed up the file to /private/tmp/claude-501/s/758269229874/scratchpad/ux-loop/backup-round-3.html. I took screenshots and checked them visually: /private/tmp/claude-501/s/758269229874/scratchpad/ux-loop/round-3/designer-checkup.png, designer-checkup-date.png, designer-android-checkup.png, designer-save.png, designer-swapped.png and designer-android-plan.png, all in that round-3 folder. iOS and Android both look right, nothing is clipped and the tap targets are big enough. I also ran a JS smoke test on 23 deep-link views (every view plus all four stop variants, date=set, swapped=1, and markus, android and the aubergine dislike together), with --enable-logging. There were no 'Uncaught' errors. An interaction test ran on a scratch copy and all 11 checks passed: questions show without a date, unticking works, adding your own question works, askQ and the share text are correct, the Check-up and Shopping sheets have the right titles, the swap message appears inline with Undo, it hides on another day and comes back on the original day, Undo restores the meal, and the Week sheet has 4 options. The facilitator panel, Shift+F, shot(), the check-in toggle, the simulated badge and tags, and the 112 footer are unchanged. Known limits: I couldn't test the native share menu or the clipboard fallback in headless Chrome, only that the code paths exist. The shopping list text comes from the plan's fixed list, as before, so the shopping list isn't actually recalculated after a swap even though the swap message says it was updated. Own questions are lost on reload because nothing is stored.

## QA result

**Overall: PASS** · Regressions: 0

| Check | Result | Note |
|---|---|---|
| All deep-link views load without Uncaught JS errors on iOS and Android | pass | Tested 20 views x 2 devices (16 views + stop=preg/age/eat/flag), plus swap&dis=bulgur, plan&dis=lentil, plan&dis=aubergine, plan&checkin=1, and the plan and meal views with prof=markus. 0 errors in every log. A test page that throws on purpose was caught, so the error check works. Screenshots are in /private/tmp/claude-501/s/758269229874/scratchpad/ux-loop/qa/ |
| Welcome + scope notice | pass | The 'What it does / What it doesn't do' card and 'Lifestyle support, not medical advice' line are present (line ~483). |
| Safety gate + 4 stop screens | pass | The gate renders Yes/No radio groups. stop=preg, age, eat and flag all render. The flag screen shows Call 112. |
| Profile incl. 'Foods you never want to see' | pass | The line-511 input has id=dis with a label and aria-describedby. |
| Loading, 7-day plan + day tabs | pass |  |
| Medication notice (levo) | pass | medFlag() checks /levo/thyrox/thyro/i at line 459. The note at line 537 includes 'Keep taking it exactly...', a dismiss button and a source link. |
| Why this + source + 'No source found' | pass | The source card is at line 560. 'No source found' appears at lines 555 and 561 for entries with s:null. |
| Swap sheet blocked option + reason | pass | With dis=bulgur, the swap shows a crossed-out locked option: 'contains bulgur (you said never show)', plus the nut-allergy block. The logic at line 712 matches the original. The new sheet also adds 'Keep the original' after a swap. |
| Dislike replacement tag on plan | pass | plan&dis=lentil shows a 'Replaced: you don't eat lentil' tag on Monday lunch (line 542). |
| Error + basic plan | pass | Shows 'Try again' (retry) and 'Use a basic plan for my condition' (basic). |
| Shopping list, recipe detail, condition explainer | pass | The shopping list is in the bottom nav and is grouped by aisle. The meal view has ingredients and steps. The explainer opens from toExplain (line 549/678) and has a source card. |
| Edit profile + 'Change safety answers' | pass | Line 503, data-a=toGate. |
| Save sheet (print + download) | pass | openSave() at lines 716-722 offers Share week, Share shopping list, Print or save as PDF (doPrint), and Download a copy (.html) (doDownload). |
| Check-up card + .ics button | pass | data-a=ics at line 595. The handler at line 683 creates a VCALENDAR file named checkup.ics. |
| Check-in hidden unless toggle on | pass | The day-3 check-in button only appears when F.checkin && d===2 (line 548). It is turned on by f-ci or &checkin=1. |
| Facilitator panel controls wired + shot() | pass | d-ios, d-and, f-prof, f-cmp, f-err, f-ci, f-skip and f-reset exist at lines 250-257. Their handlers are at lines 751-762. shot() at line 764 handles every listed view and the prof, dev, dis and checkin params. |
| Badge 'Prototype – AI responses are simulated', 'Simulated explanation' tags, 'Not medical advice' footer | pass | Lines 265 and 269. Tags appear at lines 554, 555, 560 and 561. All are visible in every screenshot. |
| No calories/weight charts/streaks/badges/gamification | pass | grep -i calor/streak/kcal finds only 3 lines (287, 517, 556), and each one says the app does NOT count calories or set calorie targets. No streaks or kcal. |
| No external resources except source links | pass | 0 matches for src="http, @import and <link. The only external URLs are the source hrefs. |
| Labels on inputs | pass | All id'd inputs (med, dis, budget, inj, h, w, steps, myq, tdate) have a matching label for=. Radios and checkboxes sit inside a <label class=chip>. f-prof is wrapped in a label. The Android icon-only back button has aria-label=Back. |
| Touch targets >= 44px | pass | Main app controls set min-height 44-56px. There are 2 small exceptions, both already in the original version (not regressions): the .why 'Why this?' chip is min-height 36px (line 156), and the .chgcard 'Why?' button on the adapted screen is min-height 32px (line 180). Facilitator panel buttons are 40px, but they sit outside the app. |
| Note (not a regression) | pass | The adapted (check-in research) screen still says 'Sunday: batch-cook added', although the team removed batch cooking from scope. This text was already in the pre-loop file. The swap sheet with dis=bulgur offers no option you can pick except Cancel (both alternatives are blocked). This matches the original behaviour. |

## Changes by the PM after the loop

| Change | Reason |
|---|---|
| Put **"Why this?"** back on every meal row on the plan (next to Swap; hidden in comparison mode) | The designer had moved it into the meal detail only. The prototype contract measures whether participants open "Why this?" without being asked (H2). Hiding it would bias that result. |
| **Hosted mode** for the claude.ai artifact: Share copies as text, Print is hidden, downloads (.html week, .ics) go through the platform's downloads capability | The artifact viewer blocks printing, Web Share and plain downloads. The local file keeps all options. |

## Open points for the team

- **Screening questions:** the designer replaced the placeholders with wording based on the **SCOFF** questionnaire, a widely used eating-disorder screen. This is a **placeholder until the clinician chooses the instrument** (BL-05, open question in the [MVP feature list](../05-roadmap/mvp-feature-list.md)). Don't present it as the final screen.
- **Height/weight** stay as optional "portion sizes" fields, folded away at the end of the profile. Aylin still disliked them. Ask real participants (Persona A and the ED-safety lens) before keeping them in the MVP (F3).
- The **adapted** (check-in research) screen still mentions "batch-cook", although batch cooking was rejected for the MVP. That's fine as a research option, but note it when running check-in sessions.
- Synthetic issues to **test with real users**: whether swap + undo is found without help, whether the Check-up tab is understood, and whether the "Simulated" tag lowers trust in the explanation (Aylin round 1, issue 5).
