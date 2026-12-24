---
name: find-people
description: Finds and unlocks real people who publicly reviewed a business software product, with their name, title, company and LinkedIn profile, using the person's Backchannels account and credits. Use when someone wants names or a list of people who know a competitor's product, not only a count, or asks about people they already unlocked in Backchannels.
argument-hint: "[who you want, e.g. 10 sales leaders who reviewed Gong]"
---

# Find people who reviewed a product

This uses the person's own Backchannels account. Unlocking someone costs 1
credit, so nothing is unlocked before they agree to a number.

What they asked for: $ARGUMENTS

If the Backchannels tools aren't there or ask for a sign-in, tell the person to
type `/mcp`, choose backchannels and sign in. If they don't want an account, use
the who-reviewed skill: it gives counts without one.

## Steps

1. `find_products` for each product they named. Use the spellings it returns. If
   several fit (Zendesk has Sell, Support Suite and others), use the one that
   fits what they sell and say which.
2. `count_people` with their filters. Tell them how many people match, and how
   many credits they have. If it says `already_unlocked`, they have some of
   these people already: `list_unlocked_people` shows them, free. If it says
   `free_start`, the account is new: say what it started with.
3. Agree on a number. If they already gave one, that is the number. If they
   didn't, ask. Never choose it for them, and never unlock more to fill a list.
4. `unlock_people` with that number and the same filters. It takes up to 25 at a
   time. For more, repeat until you reach the number they agreed to.
5. Show a table: name, title, company, LinkedIn. Then one line with the credits
   used and left.

For people they already have, use `list_unlocked_people`. It is free. Don't
unlock again.

Countries take a code (`US`, `USA`) or the English name. If a tool answers
that it doesn't know a product or a country, say so and offer what it
suggests. Never guess a count.

## Be accurate

- They **reviewed** the product. Some may have stopped using it, so don't call
  them current customers or users.
- When the answer says we are confirming that someone still works there, say so.
  If they left, the credit comes back.
- There are no email addresses or phone numbers. Don't guess them.
- If a message to these people is wanted, write it for the person to send. Say
  "I saw you reviewed Gong", never that you know they use it today.
