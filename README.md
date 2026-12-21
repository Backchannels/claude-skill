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

It covers about 750 business software products. No account or API key needed.

## Install

In Claude Code:

```
/plugin marketplace add backchannels/claude-skill
/plugin install backchannels@backchannels
```

Then ask a question, or type `/backchannels:who-reviewed` and a product name.

## What you get

Counts: people, companies and the most common roles. Anything under 10 shows as
"fewer than 10". You don't get names here. To see the people, open the
product's page on [backchannels.co](https://www.backchannels.co) and sign up.

These people wrote a public review of the product. Some may have stopped using
it, and they are not all of its customers.

## What it sends

The product and the filters you asked about, to the Backchannels API. Nothing
else from your conversation or your files. The whole skill is one readable
file: [SKILL.md](skills/who-reviewed/SKILL.md).

## Help

Questions or a missing product: info@backchannels.co, or open an issue.

If you are in our data and want out, use
[backchannels.co/remove](https://www.backchannels.co/remove).

## License

[MIT](LICENSE) for the code in this repository. It doesn't cover the
Backchannels service or its data, which have their own
[terms](https://www.backchannels.co/terms-of-service).
