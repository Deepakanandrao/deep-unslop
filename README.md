# deep-unslop

A Claude skill that removes the AI sound from writing and the AI look from decks and marketing websites. It does not cover SaaS web apps or dashboards.

## What's inside

The skill has four parts.

1. **Content rules.** No em dashes, no "It's not X. It's Y." sentences, varied sentence and paragraph length, plain verbs, no stock phrases, no reflexive triplets, and one conclusion at most.
2. **Design rules.** A set of hard bans (no pills, no default gradients, no eyebrow headings, no card borders, no one-sided borders, two or three font sizes), then an audit, a direction step and nine ordered fix passes. Decks get their own short list.
3. **Recurring mistakes.** A running list that grows. When a mistake slips through, add it with its fix.
4. **Pre-launch checklist.** Tickable checks for marketing sites: responsive layout, links, forms, content, SEO, performance, privacy, hosting and a final pass on the live site.

## Install

As a skill, copy the folder into your skills directory:

```
cp -r skills/deep-unslop ~/.claude/skills/
```

As a plugin, test it locally with:

```
claude --plugin-dir ./deep-unslop
```

The plugin manifest lives in `.claude-plugin/plugin.json`. Skills under `skills/` load automatically.

## Credits

The design workflow (audit, direction, passes) was shaped by [heyDamir/unslop](https://github.com/heyDamir/unslop), which is licensed CC BY 4.0. The brand and design framing draws on the brandkit skill in Leonxlnx's imagegen skills, the rampstackco brand skills, and Anthropic's frontend-design skill. This repo borrows ideas, not text. The pre-launch checklist adapts a video walkthrough on shipping AI-built websites.

## License

MIT. See [LICENSE](LICENSE).
