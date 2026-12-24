# Backchannels for Claude

Ask Claude who reviewed your competitor's software.

```
> /backchannels:who-reviewed Gong

387 people at 318 companies reviewed Gong.
Most common roles: Account Executive (76), Sales Manager (37),
Account Manager (35), Customer Success Manager (34).
```

You can narrow it by department, company size and country, or compare products:

- "Who reviewed Zendesk Support Suite at companies with 51 to 200 people?"
- "How many people in sales reviewed Gong in the US?"
- "Has anyone reviewed both Gong and Salesloft?"

It covers about 750 business software products. Counting needs no account or API key.

## Install

In Claude Code:

```
/plugin marketplace add backchannels/claude-skill
/plugin install backchannels@backchannels
```

Then ask a question, or type `/backchannels:who-reviewed` and a product name.

## What you get

**Without an account:** counts of people, companies and the most common roles.
Anything under 10 shows as "fewer than 10". No names.

**With a Backchannels account:** the people themselves, for 1 credit each. A
new account starts with a few free contacts (one free account per company).

```
> /backchannels:find-people 10 people in sales who reviewed Gong
```

Claude counts first, agrees on a number with you, then unlocks them: name,
title, company and LinkedIn profile. There are no email addresses. To connect
your account, type `/mcp`, choose backchannels and sign in. To disconnect, go to
[backchannels.co/connect](https://www.backchannels.co/connect).

These people wrote a public review of the product. Some may have stopped using
it, and they are not all of its customers.

## What it sends

The product and the filters you asked about, to the Backchannels API, and with an
account, how many people to unlock. Nothing else from your conversation or your
files. Both skills are plain text you can read:
[who-reviewed](skills/who-reviewed/SKILL.md) and
[find-people](skills/find-people/SKILL.md).

## Help

Questions or a missing product: info@backchannels.co, or open an issue.

If you are in our data and want out, use
[backchannels.co/remove](https://www.backchannels.co/remove).

## License

[MIT](LICENSE) for the code in this repository. It doesn't cover the
Backchannels service or its data, which have their own
[terms](https://www.backchannels.co/terms-of-service).
