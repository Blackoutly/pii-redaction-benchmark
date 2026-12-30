# How it was measured

## What is measured

The values that should be hidden are marked in every document. Every program gets the same text, and we count how many of those values it suggests hiding.

## When a value counts as found

- Every letter and digit of it is covered. Half of a name is not found.
- If the value is repeated in the document, every place is covered.
- The name a program gives to the kind does not matter, only that the value would be hidden.

In the tables by kind and by country (`results/by-kind.csv`, `results/by-country.csv`) a value counts as found when it is covered whole at least once in the document.

## Kinds that are not counted

The sets of other authors also mark what Blackoutly does not look for: age, sex, marital status, nationality, a town without an address, times and the like. These kinds are not counted for **any** program. The list was fixed before we saw the results of the other programs: `results/not-counted.json`.

## Programs

| Program | Version | How it was used |
|---|---|---|
| Blackoutly with AI | 2026.1.0, before release | rules and the AI add-on, all kinds switched on |
| Blackoutly without AI | 2026.1.0, before release | rules only, all kinds switched on |
| bards.ai | eu-pii-anonimization-multilang-v3 | default settings |
| OpenAI Privacy Filter | openai/privacy-filter | default settings |
| Microsoft Presidio | 2.2.366 | small spaCy models, score of at least 0.35, card recognizer switched on for every language |

Everything was measured on one computer on 29–30 December 2026. No text was sent to the internet.

## Wrong suggestions

Suggestions in places where nothing is marked. The labels of other authors' sets are not always complete, so some of these suggestions may be right there.

## Averages

Every row has the same weight, so that the largest set does not decide everything. We give the average of all rows and of other authors' sets only, each in two ways:

- **all kinds Blackoutly looks for**: favours us, because the other programs do not look for some of them, such as amounts or health data;
- **only the kinds all five programs look for**: names, e-mail addresses, phone numbers, addresses, dates of birth, bank accounts and payment cards. This is the fairest comparison.

## Speed

108 texts of the final set, about 240 words each, one at a time, without the time a program takes to start. The AI models had 4 processor threads.

## Scans

Every document was turned into images three times, by a program: scanned well, moderately well and poorly. Blackoutly reads the text with OCR first. **CER** is the share of letters read wrongly, **WER** the share of words; we give the median: half of the documents have no more errors than that.

## What to keep in mind

- We measured our own program. That is why the method and the figures are public.
- The documents of our final set were written by AI (Claude), and all the data in them is made up.
- The final set was measured five times, but the program was not corrected by its errors.
- One half of REDACT was used to improve our rules and AI. The other half was measured.
- One half of PrivacyBench+ and of Universal NER was used to improve our rules. The other half was measured.
- Blackoutly's AI add-on is built on the bards.ai model and trained further.
