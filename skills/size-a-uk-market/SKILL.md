---
name: size-a-uk-market
description: Sizes a UK business market by sector and area. Use when the user asks how big a UK market is, wants to compare regions, plan sales territories, or choose which UK sector or area to target first.
---

# Size a UK market

Uses `find_sectors`, `find_areas` and `count_and_price` from UK Databases. No account is needed.

## Steps

1. Agree the sector, or the two or three sectors to compare.
2. Choose the areas: the regions or counties the user named, or the main UK regions if they want the whole country.
3. Get the ids with `find_sectors` and `find_areas`, then call `count_and_price` once for each sector and area you compare. Keep it to about 12 calls. If more are needed, start with regions and go deeper only in the strongest ones.
4. Put the results in one table: area, businesses, businesses with a telephone number, businesses with an email, where the tool gives them.
5. Say which area looks strongest and why, using only the counts. If the user sells to larger companies, repeat the top areas with a size or turnover filter.

## Rules

- These are counts of businesses held in the UK Databases database, not an official statistic. Say so once.
- Quote counts exactly as returned.
- Do not create an order from this skill. If the user wants the list itself, use the find-uk-business-leads skill.
