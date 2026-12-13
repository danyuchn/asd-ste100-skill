---
name: asd-ste100
description: "Rewrite technical English into clear, unambiguous prose."
version: 0.5.0
author: danyuchn (danyuchn), Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [technical-writing, controlled-language, clarity, disambiguation, ste100]
    related_skills: []
---

# ASD-STE100 Skill

Rewrite dense or ambiguous English into short, literal, active-voice prose. Use the discipline of ASD-STE100 for agent messages, tool descriptions, error messages, procedures, prompts, and status reports.

This skill is inspired by ASD-STE100. It does not reproduce or certify compliance with the official dictionary. Use the official ASD standard when exact aerospace or defense compliance is required.

## When to Use

Use this skill when:

- A human or agent could read an instruction in more than one way.
- Another agent, a translation system, or a non-native English reader will consume the text.
- A tool description, error message, prompt, procedure, or status report is dense or hedged.
- The user asks to disambiguate text, apply STE100, simplify technical English, or show a before-and-after rewrite.

Do not use it for creative, marketing, or persuasive copy when voice and nuance are the goal.

## Prerequisites

- No external service or API key is required.
- Use `read_file` when the source is in a file.
- Use `terminal` with Python 3 to run `scripts/ste-lint.py`.
- The official ASD-STE100 dictionary is the source of truth for approved words. This repository summarizes rule categories and does not redistribute that dictionary.

## How to Run

For a direct rewrite, load this skill and provide the source text with a request such as:

- `Disambiguate this tool description.`
- `Rewrite this error message so an agent cannot misparse it.`
- `Apply STE100 to this procedure.`
- `Show the before-and-after changes.`

Use **Strict** mode for procedures, safety text, error messages, tool descriptions, and inter-agent instructions. Use **STE-flavored** mode for READMEs, changelogs, explanatory prose, and PR descriptions.

## Quick Reference

Run the deterministic linter through `terminal`:

```text
terminal(command="python scripts/ste-lint.py FILE", timeout=60)
terminal(command="python scripts/ste-lint.py --json FILE", timeout=60)
terminal(command="python scripts/ste-lint.py --baseline N FILE", timeout=60)
terminal(command="python scripts/ste-lint.py --disable rule1,rule2 FILE", timeout=60)
terminal(command="python scripts/ste-lint.py --selftest", timeout=60)
```

The linter reads stdin when no file is given. It exits with code 1 when hard findings exceed the baseline and code 2 for a usage or input error. It never flags hedges or modality.

## Procedure

1. Choose Strict or STE-flavored mode from the text type. Keep the mode internal unless the user asks for the analysis.
2. Read the source once for meaning before changing its wording.
3. Identify every condition, qualifier, number, scope limit, and uncertainty marker. Treat these as content.
4. Split separate actions, conditions, warnings, and fallback paths into separate sentences or list items.
5. Prefer active voice, simple tenses, explicit subjects, and common words.
6. Replace nominalizations with verbs and soft phrasal verbs with plain verbs.
7. Keep one name for one concept. Do not rotate synonyms for style.
8. Preserve modality. Do not change `may have failed` to `failed`, and do not add a cause, frequency, or mechanism that the source does not state.
9. Use `terminal` to run `scripts/ste-lint.py` for a mechanical first pass when the source is in a file. Review every finding. A clean linter result covers only the configured structural checks.
10. Return the result in the requested format. If the source already complies, do not force changes.

Completion criterion: the rewrite preserves the source meaning, separates actions and conditions, and contains no unresolved ambiguity that the rewrite introduced.

## Core Rules

### Structural rules

Apply these rules in both modes:

- Use active voice when the actor is known and relevant.
- Put one instruction or claim in each sentence.
- Use no semicolons. Split the clauses into separate sentences.
- Keep instructions at 20 words or fewer when possible. Keep descriptions at 25 words or fewer when possible.
- Keep noun clusters to three words or fewer. Recast longer clusters with a clear prepositional phrase or relative clause.
- Do not omit the subject, verb, article, condition, or other sentence part to save words.
- Put three or more steps or conditions in a numbered or bulleted list.
- Keep one topic per paragraph and no more than six sentences per paragraph.
- Put safety-critical conditions at the start of the instruction.

### Lexical rules

Apply these as guidance unless the official dictionary is available:

- Use one word for one action throughout the document.
- Prefer a common, plain word over a formal synonym.
- Use a verb for an action instead of a noun phrase such as `perform an analysis`.
- Avoid soft phrasal verbs such as `spin up`, `reach out`, `kick off`, and `circle back`.
- Keep necessary domain terms. Define a term once when a reader may not know it.

### Tense and modality

ASD-STE100 generally prefers the infinitive, imperative, simple present, simple past, simple future, and past participle used as an adjective. Keep a compound form when removing it would change current relevance or uncertainty. For example, keep `may have failed` when the source does not establish that failure occurred.

## Output Format

Default output is the rewritten text only. Do not add a preamble, mode announcement, violation count, summary, or closing offer.

If the rewrite keeps longer wording to preserve precision, add one line after the text:

```text
Kept as-is: <phrase> — shortening it would remove <precision>.
```

When the user asks for the reasoning, return a Markdown table with these columns:

```markdown
| Rule violated | Original | Simplified |
|---|---|---|
| Present perfect tense | "We have received your request." | "We received your request." |
```

Follow the table with one line for any wording that you deliberately did not simplify. State the precision that it preserves.

## Linter Scope

`scripts/ste-lint.py` is a deterministic, standard-library-only heuristic. It checks:

- Semicolons.
- A short list of soft phrasal verbs.
- Common nominalizations.
- Marketing adjectives.
- Possible passive voice.
- Compound tenses, including irregular participles.
- Sentences over the 25-word descriptive cap.
- Synonym rotation within a file.
- Dangling conjunctions in supported Markdown list items.

It does not prove meaning preservation, check the official dictionary, enforce the 20-word instruction cap without text-type context, or check noun clusters. Advisory findings for passive voice and compound tenses do not fail the run. Use `--baseline N` for existing documents and `--disable rule1,rule2` only when the exception is deliberate.

The repository contains intentionally invalid `examples/linter-edge-cases.md`. Do not use that file as compliant prose.

## Boundaries

This skill will:

- Rewrite ambiguous or dense English into short, literal, active-voice sentences.
- Preserve facts, conditions, scope qualifiers, numbers, and uncertainty.
- Suggest a glossary entry for a domain term that must remain.
- Explain the changes when the user asks for a rule table.

This skill will not:

- Reproduce ASD's official approved-word dictionary.
- Guarantee aerospace or defense certification.
- Simplify creative, marketing, or persuasive copy when style is intentional.
- Remove a safety condition, exception, hedge, or scope qualifier to meet a length target.
- Make weak content true or useful. It changes form, not substance.

## Pitfalls

- A shorter sentence can make a claim stronger. Check modality before accepting it.
- Passive voice is not always wrong. Keep it when the actor is unknown or irrelevant.
- A zero linter result is not proof of STE compliance or meaning preservation.
- The linter uses heuristics. Review findings in context.
- Do not claim exact ASD-STE100 compliance without the official standard and dictionary.

## Verification

A rewrite is verified when:

- Every source fact, condition, number, qualifier, and hedge remains present.
- Each sentence has one clear purpose.
- The reader can identify the actor for each action, or the text explains why the actor is unknown or irrelevant.
- The linter has been run when a file is in scope, and its exit code and findings are understood.
- The requested output format is satisfied.

Run the repository checks with `terminal`:

```text
terminal(command="python scripts/ste-lint.py --selftest", timeout=60)
terminal(command="python scripts/ste-lint.py examples/linter-edge-cases.md", timeout=60)
```

The self-test must exit 0. The edge-case fixture must report exactly two dangling-conjunction findings and exit 1.

## Additional Resources

- `references/writing-rules.md` — rule categories and source links.
- `examples/before-after.md` — worked examples and modality-preservation cases.
- `scripts/ste-lint.py` — deterministic structural linter.
- Official source: <https://www.asd-ste100.org/>.
