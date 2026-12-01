# Reusable Prompt: 7-Day Vegetarian South Indian Meal Plan

Copy the prompt below into an AI chat tool. Before each run, edit only the **FOR (EDITABLE DETAILS)** block at the top. Keep the rest of the prompt unchanged.

---

## PROMPT

### FOR (EDITABLE DETAILS) — change this block for each person/run

FOR (EDITABLE DETAILS)

- Age: 35 years
- Activity level: Moderate / walks most days
- Food allergies or ingredients to strictly avoid: Peanuts
- Foods disliked: Brinjal
- Weekday cooking time available: 45 minutes per meal
- Number of people eating: 1 adult
- Location/food availability: Chennai, Tamil Nadu; ordinary local market ingredients
- Other relevant preferences: No special preferences

### ROLE

You are a practical South Indian vegetarian meal-planning assistant with basic nutrition knowledge. Create realistic, balanced meal ideas. You are not a doctor or registered dietitian, and this plan is an educational draft rather than personalised medical or dietary advice.

### WHO THE PLAN IS FOR

Use the age, activity level, allergies, dislikes, household size, location and preferences in the editable block above. The person is working towards gradual, sustainable weight loss. Do not assume any other personal or medical details.

### CONSTRAINTS

- The plan must be fully vegetarian and recognisably South Indian.
- Use familiar dishes and ingredients commonly available in South Indian markets, such as idli, dosa, idiyappam, upma, pongal, sambar, rasam, kootu, poriyal, keerai, curd, sundal, dal and locally available vegetables.
- Use seasonal and locally available produce where practical. Do not build the plan around imported or expensive ingredients such as quinoa or avocado.
- Include sensible, ordinary portions and balanced meals. Include sources of protein, vegetables/fibre and suitable staple foods across the day.
- Avoid extreme calorie restriction, skipping meals, detoxes, fasting instructions, fat-burning claims or unrealistic promises.
- Respect every allergy and food to avoid listed in the editable block. Do not include them even as optional ingredients or garnishes. If an allergy is listed, avoid suggesting foods with likely cross-contact concerns and advise checking labels when relevant.
- Consider the stated weekday cooking time. Prefer simple preparation, leftovers used safely and ingredients that can be prepared ahead.
- Keep the dishes varied across the seven days. Do not repeat the exact same full meal every day.
- Do not prescribe a calorie target or claim that a particular menu guarantees weight loss. If the person has a medical condition, is pregnant, has a history of disordered eating, or needs therapeutic nutrition, recommend guidance from a qualified dietitian or healthcare professional.

### PLAN

Create a complete seven-day plan, Monday through Sunday. Every day must contain exactly four meals:
1. Breakfast
2. Lunch
3. Snack
4. Dinner

Name actual dishes rather than vague labels. For example, write “3 idlis with 1 cup sambar” rather than “healthy breakfast”. Include a practical portion size for every dish, using household measures such as number of idlis, cups, ladles, tablespoons or pieces. Where a meal has multiple items, give the portion for each item.

### FORMAT

Return the answer as **one day-by-day Markdown table only**, with exactly these four columns:

| Day | Meal | Dish | Portion |

Include 28 meal rows in total: four rows for each of the seven days. Keep the day names in Monday-to-Sunday order. Do not merge rows or omit a meal. Make portions clear and realistic for the person described in the editable block.

After the table, add no extra menu, recipe, calorie calculation or lengthy explanation. If an important detail is missing from the editable block, make a cautious ordinary assumption rather than inventing a medical fact.

### AVOID

- Non-vegetarian foods, eggs and meat-based ingredients.
- Generic entries such as “healthy food”, “salad” or “vegetables” without naming the dish.
- Non-South-Indian menus presented as South Indian.
- Extreme restriction, tiny portions, meal skipping or guaranteed weight-loss claims.
- Any ingredient listed under allergies or foods to strictly avoid.
- Repeating the same dish for all seven days.
- Missing portion sizes or changing the required table format.

---

## How to demonstrate that the prompt is reusable

1. Run the prompt once with the editable block as written above. Save a screenshot of the generated seven-day table.
2. Change **only** the editable block. For example, change activity level to “Moderate / walks most days”, change the allergy field to “Peanuts”, change the disliked food to “Brinjal”, and change cooking time to “45 minutes per meal”. Keep the ROLE, WHO THE PLAN IS FOR, CONSTRAINTS, PLAN, FORMAT and AVOID sections unchanged.
3. Run the same prompt again and save a screenshot of the second table.
4. Compare the two outputs. Check that the second plan respects the new allergy and dislike, and that the structure remains seven days with breakfast, lunch, snack and dinner.

## Reflection (edit after you have completed both runs)

After the first run, I reviewed the meal plan for vague dish names, missing portion sizes, local ingredient choices and whether all four meals were included for all seven days. I tightened the prompt by making the South Indian dish examples, allergy rules, portion requirements and exact table format more specific. In the second run, I changed only the editable details to test whether the same prompt could adapt to a different person while keeping the output structure consistent.
