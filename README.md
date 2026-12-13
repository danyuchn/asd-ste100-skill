# ASD-STE100 Skill for Hermes Agent

Rewrite dense or ambiguous English into clear, literal, active-voice prose. This skill applies the discipline of [ASD-STE100 Simplified Technical English](https://www.asd-ste100.org/) to agent messages, tool descriptions, error messages, procedures, prompts, and status reports.

It is inspired by ASD-STE100. It does not reproduce the official approved-word dictionary or certify compliance with the standard.

## Install for Hermes Agent

Clone the repository into the active Hermes skill directory:

```bash
git clone https://github.com/danyuchn/asd-ste100-skill "${HERMES_HOME:-$HOME/.hermes}/skills/asd-ste100"
```

Then verify that Hermes can see the skill:

```bash
hermes skills list
```

If the directory already exists, update it with `git pull` from that checkout. The current session may need to restart before it discovers a newly installed skill.

## Use

Load the skill when you need to:

- Disambiguate a tool description or inter-agent instruction.
- Rewrite an error message so an agent cannot misparse it.
- Apply STE100-style rules to a procedure or safety message.
- Simplify a README, changelog, or status report without adding claims.
- Show a before-and-after table of the changes.

Use Strict mode for procedures, safety text, error messages, tool descriptions, and inter-agent instructions. Use STE-flavored mode for explanatory prose, READMEs, changelogs, and PR descriptions.

Default output is the rewritten text only. Ask for the rule table when you need the explanation.

## Linter

The repository includes a deterministic, standard-library-only linter:

```bash
python scripts/ste-lint.py FILE
python scripts/ste-lint.py --json FILE
python scripts/ste-lint.py --baseline N FILE
python scripts/ste-lint.py --disable rule1,rule2 FILE
python scripts/ste-lint.py --selftest
```

It checks configured structural patterns such as semicolons, selected phrasal verbs, nominalizations, marketing adjectives, possible passive voice, compound tenses, long sentences, synonym rotation, and dangling conjunctions in supported Markdown list items. It does not compare an original with a rewrite, verify meaning preservation, or check the official ASD dictionary.

Run the repository self-test:

```bash
python scripts/ste-lint.py --selftest
```

The intentionally invalid fixture `examples/linter-edge-cases.md` should report two dangling-conjunction findings and exit 1.

## Repository Layout

- `SKILL.md` — Hermes Agent skill definition.
- `references/writing-rules.md` — paraphrased rule categories and sources.
- `examples/before-after.md` — worked examples.
- `examples/linter-edge-cases.md` — intentional linter fixture.
- `scripts/ste-lint.py` — deterministic linter.

## Scope

This skill fixes the form of a text, not its substance. It preserves facts, conditions, numbers, scope qualifiers, and uncertainty. It is not a substitute for the official standard when exact aerospace or defense documentation compliance is required.

## Other Languages

- [Hebrew adaptation](https://github.com/g4lb/asd-ste100-hebrew-skill)
- [Indonesian adaptation](https://github.com/jshsinaga/asd-ste100-indonesian-skill)
- [Russian adaptation](https://github.com/erwinete/asd-ste100-ru)
- [Vietnamese adaptation](https://github.com/anvyxhq/asd-ste100-multilingual)

These adaptations are not official ASD-STE100 standards.

## Sources

- [ASD-STE100 official site](https://www.asd-ste100.org/)
- [ASD-STE100 — About STE](https://www.asd-ste100.org/about_STE.html)
- [ASD Europe — Simplified Technical English](https://www.asd-europe.org/standards-specifications/simplified-technical-english/)
- [TechScribe — ASD-STE100 Simplified Technical English](https://www.techscribe.co.uk/techw/asd-simplified-technical-english.htm)

## License

MIT — see [LICENSE](LICENSE).
