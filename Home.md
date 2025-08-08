About NoSh
NoSh (“NoSh**”) is a public-facing nutrition platform. The mission is to give people clear, honest, evidence-based guidance on choosing better supermarket products, helping to reduce intakes of high saturated fat, salt, and sugar.

It’s based on:
Nutritional science (dietary recommendations, nutrient function, population-level dietary patterns).
The latest UK and Irish population health studies.
EU food regulations and labelling rules.
I currently write articles focusing on one supermarket staple at a time (e.g., chocolate, breakfast cereals), translating nutritional science into simple, actionable advice.

The App Concept – MVP
The idea is to make nutrition guidance extremely simple:
Once a month, the user uploads photos of everything they eat/drink for 3 consecutive days.
AI image recognition (e.g., Google Vision, Azure) identifies foods and groups them into categories (fruit, vegetables, high-fibre cereals, sugary drinks, oily fish, processed meats, etc.).
The app applies nutrition rules to detect patterns (low fibre, low omega-3, excess sugary drinks, etc.).
The user receives 3 personalised, practical goals for the month.
At month’s end, the app asks if the goals were achieved, liked, and whether to repeat or change them.

Key Requirements
100% photo-based (no manual entry).
GDPR compliant; option to delete photos after analysis.
Simple, clean interface with minimal text.
Initial release should focus on testing the “3 days → 3 goals” monthly flow.
Master Rules List (Evidence Base)
All rules are based on population health guidelines (Ireland, UK, WHO, EFSA).
These never change — they define the safe ranges and priorities for all users.


Phase 2 – Personalised Priority Rules (for long-term users)
Used when the user has >3–4 months of food photo data.
Still follows the same master rules list, but now:
Detects persistent gaps (e.g., low fruit & veg for 4+ months).
Detects persistent strengths (e.g., always good fibre intake).
Prioritises goals to address the most persistent gaps first, even if other gaps appear temporarily.
Keeps 1 “maintenance goal” each month to reinforce strengths.

Example:
Population guideline: ≥2 veg/day.
User history: <1 veg/day for 5 months → Always keep 1 veg-increase goal until improved.
If sugary drinks are already low for 6 months → Keep a maintenance message to continue.

How It Fits in the App
Same engine (master rules) powers both layers.
Layer 1 = quick triage for new users.
Layer 2 = chronic care for established users.
At each goal cycle, the app checks:

How much data exists?
If <3 months → Layer 1 logic.
If ≥4 months → Layer 2 logic (persistent gaps get top priority).
