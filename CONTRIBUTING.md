# Contributing

Contributions are welcome: corrections, newer source editions, clearer wording and new
requirements. Read [MAINTAINING.md](MAINTAINING.md) first. It gives the sources, the decisions
behind the sets (section 4) and the editing rules (section 5).

## How to Contribute

1. For a larger change, or one that would reverse a decision in MAINTAINING section 4, open an
   issue first, so that it can be discussed before you write it.
2. Fork the repository and make the change on a branch of your fork.
3. Run `python3 tools/check.py`. It must pass.
4. Open a pull request against the main branch. The owner reviews and merges it. CI runs the same
   check; for a first-time contributor it starts once the owner approves the run.

## What a Pull Request Contains

- One topic. Split unrelated changes into separate pull requests.
- The sources it relies on, with the clause, and the date you checked each on its publisher's page.
- Where a requirement is in both sets, the change in both, or the reason the sets differ.
- A raised version and date in the set's README and in every document of the set, if the change
  alters the meaning of a requirement.

## Rules for the Text

- Never reuse or renumber an id; retire a requirement instead (MAINTAINING section 5).
- Write requirements in your own words. Do not copy text from a source.
- Do not name a person, company, customer, programme, product or sector that uses the sets, and
  cite only general standards, never sector-specific ones (D5).
- British English, plain short sentences, lines wrapped at 100 characters (tables and code blocks
  excepted).

## Security Problems

Do not report a security problem in a public issue or pull request. Follow
[SECURITY.md](SECURITY.md) instead.

## Licence

Contributions are licensed under the repository's licence, [CC BY 4.0](LICENSE).
