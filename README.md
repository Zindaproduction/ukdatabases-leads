# UK Databases Lead Finder

A Claude plugin for finding UK business leads. It connects Claude to [UK Databases](https://ukdatabases.com), a database of over 5 million UK companies and sole traders, and adds three skills.

| Skill | What it does |
| --- | --- |
| `find-uk-business-leads` | Counts and prices a prospect list by sector and area, with masked sample records, and creates an order if you ask for one |
| `size-a-uk-market` | Compares how many businesses there are across sectors and areas |
| `enrich-a-uk-list` | Checks a list you already have and shows which phone numbers, emails, websites and other details can be added |

## Install in Claude Code

```
/plugin install ukdatabases-leads --marketplace Zindaproduction/ukdatabases-leads
```

## Try it

- "How many plumbers are there in Manchester, and how much for the list with phone numbers?"
- "Compare the number of care homes in each region of England."
- "Here is my customer list. How many phone numbers can you add?"

## Accounts and payment

Counts, prices, samples and list checks need no account. Creating an order and fetching files need a free UK Databases account, and Claude asks you to sign in when that is needed. Payment is by card on ukdatabases.com. Nothing is charged inside Claude.

## What this plugin sends and fetches

The plugin contains instructions and one connection. It has no scripts, hooks or background processes, and it stores nothing on your computer.

It connects to one server, `https://ukdatabases.com/mcp`, and only when Claude uses one of its tools.

- **Sent:** the filters you ask for (sectors, areas, company size, fields and number of records). When you ask for a list to be checked, the columns and rows of that list. When you order, the order details.
- **Fetched:** counts, prices, masked sample records and links. When you are signed in, your own orders and the files you have paid for.

Lists sent for checking are used to match your businesses and to show you the result page. See the [privacy notice](https://ukdatabases.com/privacy.php) and [terms](https://ukdatabases.com/terms.php).

## Data sources, legal basis and opt-out

Records come from public registers (including Companies House), businesses' own websites and online listings, and data partners who collected them lawfully. Some records include personal data, such as a director's name or a named work email. Our legal basis is legitimate interests (UK GDPR) for B2B marketing.

Anyone listed can be removed or object by emailing compliance@ukdatabases.com or by using the [removal form](https://ukdatabases.com/privacy.php#opt-out). We suppress them from all future files, normally within 2 working days.

## Using the data

Telephone numbers are screened against TPS and CTPS before delivery. Every order comes with a 12-month licence for your own marketing. You are responsible for following UK GDPR and PECR when you contact people, including honouring opt-outs.

## Help

Email support@ukdatabases.com or read the [guide](https://ukdatabases.com/claude.php).

Licensed under the MIT License. The licence covers the files in this repository, not the business data.
