# Insights, persona and user journey

> Couldn't interview real people so these are just random examples of people who fit the user profile

## Affinity map groups

| Group (statement) | Participants | Counterexample |
| --- | --- | --- |
| "Before the trip I try to find out where to go - online, by phone or by asking" | P1, P2, P4 | P3 goes to the same store without thinking |
| "Knowing that a shop has a product doesn't help if you don't know if its in stock right now" - a photo or a producer site does not say what this store has now | P1, P2 | - |
| "Product label lists all allergens" - nobody skips it, even with prior information | P1, P2, P3, P4 | - |
| "Changed recipes and 'may contain' wording stop the shopper" | P3, P4 | P2 trusts the producer site for the exact bottle |
| "Buying for someone else, I can read the label but can't decide" | P4 (P2 partly) | P1, P3 decide for themselves |

## Insights

### Insight 1 - the exact pack and the store's shelf are two questions

- **Observation:** 3 of 4 participants tried to settle the trip before leaving (P1, P2, P4). P1 chose the store by a product photo and found a different jar with cashews at the shelf. P2 knew the exact bottle from the producer and still had to call the store.
- **Interpretation:** "available in this store" answers neither "which exact pack" nor "is it there now". Shoppers need both, from different sources.
- **Design consequence:** show the exact product and pack together with the store's stock report and its time - as separate, dated pieces of information. Offer "Call the store" when the report is old.
- **What would refute it:** if shoppers with both pieces of information still call the store every time, the stock report adds nothing.

### Insight 2 - the decision is made at the label, sometimes by someone else

- **Observation:** all 4 read the label at the shelf (P1-P4). P3 stopped at "new recipe", P4 sent a photo of the "may contain" wording to the person they cooked for.
- **Interpretation:** the service cannot replace the label, it can only prepare the shopper for it and keep the original wording.
- **Design consequence:** show allergen status in words with the original label wording, remind to check the package, and allow an item to stay unresolved instead of forcing a yes/no.
- **What would refute it:** if participants in the test say they would skip the label because the app shows a product as safe - then the wording over-promises.

## Persona

**Sam, 24 - plans one meal on the way home**

| Aspect | Description | Source |
| --- | --- | --- |
| Situation | Shops for a specific recipe after university, on the way home; has time for one store, two at most | P1, P2 |
| Goal | Get every ingredient in a version without their allergens, in one trip | P1, P2, P4 |
| Knowledge and device | Knows their allergens and trusted brands; checks the store's website or calls before leaving; always has the phone | P1, P2 |
| Constraint | Little time after work or university; stores close early; a photo may show a different pack | P1 |
| Risk | Committing to a trip on mismatched or old information; buying a changed product; a second store or a dropped recipe | P1, P3 |
| Need | The exact pack, the store's stock with its time, and the original label wording - before leaving | P1, P2, P4; audit A1, A3 |

Not represented by Sam: the routine shopper (P3), for whom changing the store is rarely needed.

## User journey: "buying the ingredients for one recipe"

| | Choose the dish | Choose the store | Decide whether to go | At the shelf | Finish or adapt |
| --- | --- | --- | --- | --- | --- |
| Steps | Picks pasta with pesto, checks what is at home | Looks at the store's website or calls | Checks the least certain item (the pesto) | Compares the jar with what was expected, reads the label | Buys, or changes the dish |
| Thoughts | "I only need pesto and parmesan" (P1) | "Do they have the right jar?" (P2) | "If they don't have it, the whole plan fails" (P1) | "Different jar - this one has cashews" (P1) | "Tomato pasta then" (P1) |
| Feeling | Relaxed | Hesitant | Cautious | Alert, frustrated | Relieved or annoyed |
| Pain point | The recipe names an ingredient, not a pack | A photo gives no store-level evidence | One unresolved item can undo the trip | Changed pack or recipe (P1, P3) | Second store or new plan (P1, P4) |
| Opportunity | Carry the dish and missing items into the search | Pair the exact pack with the store's stock and its time | Show the least certain item first | Keep product name, pack size and label wording visible | Keep the list; offer a substitute or another store |

```mermaid
journey
    title Buying the ingredients for one recipe
    section Before the trip
      Choose the dish: 4: Shopper
      Choose the store: 2: Shopper
      Decide whether to go: 2: Shopper
    section In the store
      At the shelf: 1: Shopper
    section After
      Finish or adapt: 3: Shopper
```

**Biggest pain point:** "At the shelf" - the pack or recipe differs from what the shopper expected (P1, P3). Its cause lies in the step "Choose the store" - connected to insight 1.

**Next interview priority:** a recent trip in which choosing the store was easy but the label was hard (like P3), to see when an in-store aid would help more than the comparison.
