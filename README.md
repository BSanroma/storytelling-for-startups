# Storytelling for Startups

An open methodology by Bernat Sanromà to help founders discover the transformation their startup makes possible in people's lives and turn it into a coherent, strategic narrative for every audience.

**Status: early prototype.** The methodology is being refined with its author and needs testing with real founders. It is not a substitute for their judgment or for evidence about a business.

## What the skill does

This skill acts as a narrative guide: it asks focused questions, explores what happens after someone uses a product, and helps the founder articulate a compelling and credible transformation. It connects the value exchange, audience map, needs matrix, master narrative, creative copy, investor pitch, press stories and website.

## See the method in action

These are fictional, illustrative examples—not verified customer stories or promises:

- **Input:** “Our startup automates financial paperwork for small businesses.” — **Possible discovery:** “A finance director may regain time to think and contribute to strategic decisions.” Ask the founder whether this happens and what evidence exists.
- **Input:** “We rent urban storage units.” — **Possible discovery:** “For some people, space can make it possible to keep a collection or continue a hobby they love.” Explore real stories before claiming it as impact.
- **Input:** “We need an investor pitch.” — **Possible next step:** identify who will hear it, what the product actually does, which evidence exists and what the investor may need to understand before drafting.

## The transformation card

The [Transformation Card](templates/transformation-card.md) is a short, editable checkpoint between discovery and a larger foundation document. For example:

| Field | Illustrative working note |
| --- | --- |
| Audience | Finance lead at a small business. |
| Friction | Too much time spent reconciling invoices. |
| Solution | Software that automates part of the process. |
| Change | More time available for other work — hypothesis. |
| Possible transformation | More opportunity to contribute to strategic decisions — hypothesis. |
| Evidence and limits | Unknown; ask the founder for a real example or pilot data. |
| Next question | What did a finance lead actually do with any time recovered? |

This fictional example illustrates the method; it does not demonstrate an actual result.

## A short example conversation

*Illustrative and fictional: the transformation has not been validated.*

**Founder:** We automate financial paperwork for small businesses.

**Skill:** Who feels that paperwork most in their day-to-day work?

**Founder:** Often the finance director, who spends hours reconciling invoices.

**Skill:** That sounds like a lot of attention spent on routine work. If the process takes less time, what might that person do differently?

**Founder:** They could have more time to analyze the business and help with decisions.

**Skill:** One possibility is that the tool helps them reclaim a more strategic role. That's a hypothesis for now. Does it fit what you have seen?

## Claude plugin

This repository is also a Claude plugin containing the `storytelling-for-startups` skill. It contains only Markdown and metadata: it does not run code, fetch data, connect to services or require an API key. To test it locally with Claude Code, clone the repository and run `claude --plugin-dir ./storytelling-for-startups`. In Claude, ask the skill to help you explore a startup narrative. The plugin is not yet listed in Anthropic's official directory.

### Install from the ST4ST marketplace

In Claude Code, register the repository and then install the plugin:

```text
/plugin marketplace add BSanroma/storytelling-for-startups
/plugin install storytelling-for-startups-st4st@st4st-marketplace
```

The local marketplace manifest passes structural validation; an end-to-end installation test is still needed.

## How to use it

- **Skill-compatible environment:** install or make [`skills/storytelling-for-startups`](skills/storytelling-for-startups/) available according to your environment's instructions. Invoke the skill or ask for help with a startup's strategic narrative.
- **Other assistants:** provide the assistant with [`SKILL.md`](skills/storytelling-for-startups/SKILL.md) and the relevant files in `references/`. It must be able to read those files; a link alone may not be enough.
- Try: “Help me discover the transformation my startup makes possible. Ask me questions before writing the narrative.”

The repository uses no proprietary API and requires no API key. Use your own AI assistant and provider; some services may require an account, credentials or payment. Do not put keys or sensitive business information in this repository. The skill responds in the user's language.

## Resources

- [Discovery sprint and deliverables](skills/storytelling-for-startups/references/discovery-and-deliverables.md)
- [Methodology and value exchange](skills/storytelling-for-startups/references/methodology.md)
- [Audience map and narrative matrix](skills/storytelling-for-startups/references/audiences-and-matrix.md)
- [Creativity and copywriting](skills/storytelling-for-startups/references/creativity-and-copy.md)
- [Applications: pitches, press, websites and impact](skills/storytelling-for-startups/references/applications.md)
- [Transformation card](templates/transformation-card.md)
- [Working templates](templates/README.md)

## Privacy

See [Privacy](PRIVACY.md) for what the skill does and how your chosen assistant and tools handle information.

## Author and license

Methodology by Bernat Sanromà. Original content is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it, including commercially, with attribution and an indication of changes. See [LICENSE](LICENSE). Third-party rights and trademarks are not automatically licensed. Do not publish confidential information, personal data or client materials without authorization.
