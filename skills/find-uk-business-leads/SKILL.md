---
name: find-uk-business-leads
description: Finds, counts and prices lists of UK businesses to sell to. Use when the user wants UK business leads, prospects, a company list, a telemarketing, email or mailing list, or asks how many businesses of some kind there are in a UK area.
---

# Find UK business leads

Uses the UK Databases tools: `find_sectors`, `find_areas`, `count_and_price`, `create_order`, `get_order`.

## Steps

1. **Work out who they sell to.** Take the kind of business, the area and how they will make contact (phone, email or post) from what the user said. If the kind of business is missing, ask one short question. Do not ask about anything they have already told you.
2. **Get the filter ids.** Call `find_sectors` for each kind of business and `find_areas` for each place. If a sector search finds nothing, try the plain trade name or a close synonym. Show the user which sectors you used when more than one could fit.
3. **Count and price.** Call `count_and_price` with only the fields they need: telephone for calling, email for emailing, postal address for mailing. If they gave a number of records or a budget, pass the volume that fits it.
4. **Report back** in a few lines: how many businesses match, the price for the volume, what each record contains, and two or three of the masked sample records. Give the `list_url` when the tool returns one, so they can see the list on the website.
5. **Adjust if needed.** Too few: widen the area or add a neighbouring sector. Too many: filter by size, turnover or age. Say what you changed.

## Ordering

- Only call `create_order` when the user says they want to buy. No account is needed. Give the user the payment page it returns, the price and what happens next: they pay by card on the UK Databases website, then choose a password there to open their file.
- State the number of records, the fields and the total before creating the order. The user pays on the UK Databases website; nothing is charged in the chat.
- After they say they have paid, call `get_order` and give them their file.

## Accuracy

- Quote counts and prices exactly as the tool returns them. Never estimate or round them up.
- Sample records are masked on purpose. Do not try to complete them.
- If the user plans to call or email, mention once that telephone numbers are screened against TPS and CTPS, and that they need to identify themselves and honour opt-outs.
