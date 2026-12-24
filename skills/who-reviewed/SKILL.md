---
name: who-reviewed
description: Finds how many people publicly reviewed a business software product (Gong, Zendesk, Salesloft and about 750 others), at how many companies and in which roles, using Backchannels. Use when someone asks who uses, reviewed or knows a competitor's product, wants to size or target a competitor's customers, or compares the audiences of several products.
argument-hint: "[product, e.g. Gong]"
allowed-tools: Read, Grep, Bash(curl -sG https://api.backchannels.co/api/public/count *)
---

# Who reviewed this product?

Backchannels knows people who wrote a public review of a business software
product. This skill answers with counts. It never returns names.

The product or question: $ARGUMENTS

If no product was named, ask one thing: "Who do you compete with?"

## 1. Find the product

Search `${CLAUDE_SKILL_DIR}/products.tsv` for the name, ignoring case. Each line
is a page slug, a tab, and the product's spellings joined with `~`:

    gong	Gong

- One match: use it.
- Several (Zendesk has Sell, Support Suite and others): use the one that fits
  what the person sells. If that is unclear, use the closest and say which.
- No match: say we don't have a page for it, and offer the closest names from
  the file. Don't guess a slug.

## 2. Count

    curl -sG https://api.backchannels.co/api/public/count --data-urlencode "products=Gong"

`products` takes the spellings exactly as the file has them, `~` included.
Separate several products with a comma: people who reviewed any of them are
counted once. Add `--data-urlencode "productsOp=all"` for people who reviewed
all of them.

Optional filters, each with its own `--data-urlencode`. Separate values with commas:

| Filter | Example | Values |
|---|---|---|
| `functions` | `Sales,Business Development` | A department from the list below (case doesn't matter) |
| `ranges` | `51-200,201-500` | Company size in employees, always low-high. For 1,000 or more: `1001-999999` |
| `locations` | `US,GB` | Countries: two- or three-letter codes (`US`, `USA`) or English names |
| `excludeProducts` | `Salesloft` | Leaves out people who reviewed this one too |

Departments: Administrative, Analyst, Art / Creative, Business Development,
C-Suite, Consulting, Customer Service, Design, Education, Engineering,
Engineering and Technical, Finance & Accounting, General Business, Human
Resources, Information Technology, Legal, Management, Marketing, Operations,
Product Management, Project Management, Public Relations, Research, Sales,
Strategy / Planning, Training.

There is no filter for a job title or seniority. If someone asks for "VPs of
sales", count the Sales department and say that is what it is.

The answer has `buyers` (people), `companies`, `titles` (the most common roles)
and `products` (companies per product). "fewer than 10" means exactly that:
repeat the words, never a number. The limit is 30 requests a minute; on a 429,
wait a minute.

An answer with `error` counted nothing. A product, country, department, size
or filter name we don't recognise is always an error, and it says what we
take. Say what it says. For a product we don't have, offer the names in
`products_not_found[].closest`, or look for them in the file, and count again
with the one the person picks; the same for `departments_not_found[].closest`.
Never give a count from a request that had an error.

## 3. Answer

Keep it short, in the person's language:

1. One line with the people and companies.
2. The most common roles, with their counts.
3. The link to that product's page, which shows more and is where they can sign
   up to see the people:
   `https://www.backchannels.co/companies-using/<slug>?utm_source=github&utm_medium=skill&utm_campaign=claude-skill`
4. One offer to narrow it by department, company size or country.

## Be accurate

- They **reviewed** the product. Some may have stopped using it, so don't call
  them current customers or users.
- These are the people Backchannels knows about, not all of the product's customers.
- Never invent a name, a company, an email address or a phone number, and don't
  go looking for the people elsewhere.
- If a request fails, say so. Don't answer from memory.
