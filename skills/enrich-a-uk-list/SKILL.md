---
name: enrich-a-uk-list
description: Checks a list of UK businesses the user already has and shows which missing details can be added. Use when the user has a spreadsheet, CSV or pasted list of UK companies and wants phone numbers, emails, websites, addresses, sectors or decision makers added.
---

# Enrich a UK business list

Uses `match_my_list` from UK Databases. No account is needed to check a list.

## Steps

1. Look at the columns the user has. One detail per business is enough: company name, company number, telephone, website or email. A postcode or town makes matching better.
2. Tell the user that the business columns will be sent to UK Databases to be matched, and leave out columns that are not needed, such as notes, prices or personal details about their own customers.
3. Call `match_my_list` with the column names and the rows exactly as given. Do not correct, guess or fill in values. The tool takes up to 10,000 rows; for bigger lists, tell the user to upload the file on the UK Databases website instead.
4. Report: rows sent, businesses matched, how many can have each missing detail added, and the price. Give the `list_url`, where they choose the details and pay.
5. If few rows matched, say which column would help most, usually postcode or company number.

## Rules

- Nothing is ordered or charged by this check.
- Only sure matches count. Do not describe unmatched rows as wrong.
- Quote the numbers and price exactly as returned.
