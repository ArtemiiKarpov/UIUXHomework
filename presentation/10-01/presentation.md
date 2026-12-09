<!--@slide Opening-->
# Knowing before you go

Every grocery trip with a food allergy starts with a question: will they have a version I can eat?

Pasta with pesto, five ingredients, one shopping trip on the way home.

---

<!--@slide Problem-->
# Shoppers with a food allergy decide in the aisle, label by label

- One recipe, five ingredients, every label read in the store
- Missing safe version → second store or dropped recipe
- A mistake is not an annoyance but a health risk

---

<!--@slide Evidence from the audit-->
# The deciding information was the hardest to find

![Ingredient panel with findings A2-A5](../../homework/03/evidence/ingredients-annotated.png)

- The page says allergens are **bold**; "Cashew Nuts" is plain text (A3)
- The "may contain" warning: 12 px, contrast 4.43:1, below WCAG AA (A5)
- "In stock" without a store or a time (A1)

---

<!--@slide Persona and journey-->
# Sam has time for one store - one wrong jar undoes the trip

```mermaid
journey
    title Buying the ingredients for one recipe
    section Before the trip
      Choose the dish: 4: Sam
      Choose the store: 2: Sam
      Decide whether to go: 2: Sam
    section In the store
      At the shelf: 1: Sam
    section After
      Finish or adapt: 3: Sam
```

Need: the exact pack, the store's stock with its time, and the original label wording - before leaving.

---

<!--@slide Decision-->
# Compare stores by the whole recipe, and show how fresh the data is

- Chosen from 10 ideas by impact and feasibility
- Answers: insight 1 (pack ≠ shelf) and audit A1 (stock without store or time)
- Three separate, dated facts: the exact pack, the label wording, the store's stock report
- Left out: recipe-change alerts, community confirmation

---

<!--@slide Prototype-->
# Finishing the flow must show a real choice

- First version: allergens preselected, only one store card worked - anyone reached the end
- Now: the participant ticks the allergens; all three stores open; the nearest one has no pesto without nuts
- Live demo: the Figma prototype (link in homework 10) · backup: screenshots of 03 and 04

---

<!--@slide Test-->
# Finishing the task is not understanding it

- 2 of 3 participants chose a store with all five ingredients - but 2 of 3 read "safe" as a guarantee
- Understanding scored separately: label 1/3, stock time 1/3, saved list 2/3
- Change: "no peanuts or tree nuts listed", "[store] · stock reported 06:00", "List saved - nothing is reserved"

---

<!--@slide Result-->
# Saying what was checked made people check the label

| Success criterion | Round 1 | Round 2 |
| --- | --- | --- |
| Store with all five ingredients chosen on their own | 2 / 3 | 2 / 2 |
| Names the label check first (T3) | 1 / 3 | 2 / 2 |
| Names the stock time and its limit (T4) | 1 / 3 | 1 / 2 |
| Knows that nothing is reserved (T5) | 2 / 3 | 2 / 2 |

---

<!--@slide Takeaway-->
# In this domain, the words decide whether people stay careful

Next step: test separate headings "Product label" and "Store stock" (the stock time is still misread), and ask two stores how often they could share stock data.
