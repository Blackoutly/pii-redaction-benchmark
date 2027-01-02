# PII redaction benchmark

How much personal data programs find in documents: the results, the way they were measured, and a sample of the documents to check it with.

Published by [Blackoutly](https://blackoutly.com), a Windows program that removes personal data from documents. **We measured our own program**, so the method and the sample are public, and anyone can repeat the check.

| | |
|---|---|
| Documents in our final measurement | 1,242, from 26 European countries and Brazil |
| Values to find in them | 24,424, of 25 kinds |
| Scans of the same documents | 3,726: each one scanned well, moderately well and poorly |
| Published here | 74 documents (6%): text, labels, PDF and three scans of each |
| Other authors' sets measured | 9 |
| Measured | 29–31 December 2026, on one computer, without the internet |

**Every person, company, number and event in the documents is made up.** The documents were written by AI (Claude) from our instructions.

## Results

Percentage of the values found, in digital text. The best result in each row is in bold.

| Set | Blackoutly with AI | Blackoutly without AI | bards.ai v3 | OpenAI Privacy Filter | Microsoft Presidio |
|---|---:|---:|---:|---:|---:|
| **Our final measurement**<br>1,242 documents, 27 countries | **91.5%** | 85.2% | 54.2% | 36.6% | 32.3% |
| [REDACT ¹](https://github.com/guneeshvats/REDACT-PII-Benchmark)<br>4,076 texts, 15 countries | **92.5%** | 86.7% | 80.3% | 73.5% | 64.0% |
| [CLARIN-LT](https://huggingface.co/datasets/VytautoDidziojoUniversitetas/NUS-LT-PII-corpus)<br>109 real Lithuanian documents | **77.8%** | 73.5% | 50.1% | 9.4% | 60.1% |
| [Universal NER, names only ¹](https://www.universalner.org)<br>527 texts, 4 languages | 90.5% | 72.7% | 71.3% | 24.9% | **93.7%** |
| [DialogPII](https://zenodo.org/records/20863452)<br>1,168 conversations, 8 languages | **72.6%** | 60.8% | 66.4% | 37.9% | 56.9% |
| [VESTIGE](https://huggingface.co/datasets/doctolib-lab/vestige)<br>508 medical texts, 3 languages | **85.5%** | 80.9% | 81.1% | 76.4% | 61.5% |
| [DocPII ²](https://huggingface.co/datasets/nutrientdocs/DocPII-redaction-benchmark)<br>1,101 documents, English | 92.6% | 75.3% | **98.3%** | 83.5% | 59.5% |
| [Robust-PII](https://huggingface.co/datasets/kalyan-ks/Robust-PII-Dataset)<br>5,000 texts, English | 83.0% | 64.7% | **83.1%** | 71.9% | 50.7% |
| [cv-pii-bench](https://huggingface.co/datasets/abamerdeen/cv-pii-bench)<br>40 CVs, 10 languages | **80.2%** | 63.6% | 78.6% | 60.4% | 67.3% |
| [PrivacyBench+, documents ¹](https://huggingface.co/datasets/Tracer-ML/PrivacyBench-Plus)<br>291 documents, English | **85.2%** | 77.3% | 80.3% | 67.9% | 83.6% |
| [PrivacyBench+, messages ¹](https://huggingface.co/datasets/Tracer-ML/PrivacyBench-Plus)<br>2,558 short messages, English | 47.2% | 39.8% | 62.9% | **65.6%** | 64.3% |

¹ Measured on the half we did not use while developing the program. The other half of REDACT was used to improve our rules and AI; the other halves of PrivacyBench+ and Universal NER, our rules.<br>
² Some of its values come from the Gretel set, on which bards.ai was trained. Our AI is built on bards.ai.

### Averages

Every row of the table above has the same weight. The kinds that all five programs look for are names, e-mail addresses, phone numbers, addresses, dates of birth, bank accounts and payment cards: **this is the fairest comparison**.

| Average | Blackoutly with AI | Blackoutly without AI | bards.ai v3 | OpenAI Privacy Filter | Microsoft Presidio |
|---|---:|---:|---:|---:|---:|
| Kinds all five programs look for, sets of other authors | **89.2%** | 81.0% | 86.7% | 67.1% | 75.9% |
| Kinds all five programs look for, all sets | **90.0%** | 82.2% | 87.3% | 66.7% | 75.4% |
| All kinds Blackoutly looks for, sets of other authors | **80.7%** | 69.5% | 75.2% | 57.1% | 66.2% |
| All kinds Blackoutly looks for, all sets | **81.7%** | 71.0% | 73.3% | 55.3% | 63.1% |

### Speed and wrong suggestions

| The lower, the better | Blackoutly with AI | Blackoutly without AI | bards.ai v3 | OpenAI Privacy Filter | Microsoft Presidio |
|---|---:|---:|---:|---:|---:|
| Seconds per document (about 240 words) | 0.34 | 0.21 | 0.19 | 0.25 | **0.03** |
| Wrong suggestions per 100 documents, our final measurement | 72 | **45** | 47 | 79 | 588 |

### Blackoutly in our final measurement

| Documents | Main kinds, without AI | Main kinds, with AI | All kinds, without AI | All kinds, with AI |
|---|---:|---:|---:|---:|
| Digital (PDF with text) | 93.7% | 97.7% | 85.2% | 91.5% |
| Scanned well | 93.2% | 97.6% | 84.3% | 90.9% |
| Scanned moderately well | 92.5% | 96.9% | 83.6% | 90.3% |
| Scanned poorly | 89.6% | 95.9% | 79.6% | 88.1% |

The scans are our own digital documents damaged by a computer, not real paper. In **316 real old papers** (index cards and letters from the first half and the middle of the 20th century, registration forms from the United States) Blackoutly with AI found **64.2%** of the data of all kinds, and 52.3% without AI. These documents come from other public sets and are not published here.

<details>
<summary>By kind of data, digital documents</summary>

| Kind | Values | Without AI | With AI |
|---|---:|---:|---:|
| First name and surname * | 4,890 | 93.1% | 98.3% |
| Company name * | 1,172 | 89.8% | 93.9% |
| Address * | 880 | 93.3% | 94.9% |
| Personal ID code * | 730 | 100.0% | 100.0% |
| Phone number * | 593 | 89.7% | 98.8% |
| Identity document number * | 451 | 93.3% | 97.6% |
| Date of birth * | 408 | 94.9% | 96.1% |
| E-mail address * | 366 | 100.0% | 100.0% |
| Company registration number * | 365 | 87.7% | 97.3% |
| VAT number * | 361 | 99.4% | 99.7% |
| Bank account * | 345 | 99.1% | 99.7% |
| Payment card * | 330 | 99.1% | 99.4% |
| Job title | 3,490 | 62.4% | 76.7% |
| Amount of money | 3,389 | 97.7% | 97.7% |
| Health data | 1,940 | 68.5% | 81.3% |
| Account or customer number | 765 | 77.1% | 84.7% |
| Vehicle | 716 | 96.1% | 98.2% |
| Biometric data | 559 | 77.1% | 79.8% |
| Password or access key | 507 | 74.0% | 81.9% |
| Religion, views or origin | 456 | 39.9% | 69.3% |
| Technical identifier | 356 | 96.3% | 99.4% |
| Real estate | 355 | 82.5% | 87.6% |
| Geographic coordinates | 352 | 92.3% | 93.2% |
| Customs data | 325 | 96.0% | 97.5% |
| Investment platform user | 323 | 75.5% | 90.7% |

\* main kind

</details>

By country, by kind in the scans and reading errors (CER, WER): [`results/`](results/).

## History

Every new measurement is a separate commit and a release, so earlier results stay available.

| Date | Blackoutly version | Main kinds with AI, digital | Main kinds with AI, scanned poorly | What changed |
|---|---|---:|---:|---|
| 2026-12-31 | 2027.1.0 | 97.7% | 95.9% | First public release. Crooked and grey scans are straightened and cleaned before reading. Measured before the version number was changed from 2026.1.0 |
| 2026-12-30 | 2026.1.0, before release | 97.7% | 81.8% | First published measurement |

Only results measured in the same way can be compared. If the documents or the way of counting change, the last column says so.

## What to keep in mind

- Our final set was made by us, and almost all of its kinds are ones Blackoutly looks for and some of them other programs do not, so it favours our program.
- Our final set has no documents from Canada, Iceland, Russia or the United States. Blackoutly looks for the data of these countries too, but they are still in beta.
- We measured with it six times, but did not correct the program by its errors.
- Made-up documents are tidier than real ones. In real documents, above all in old scans, less is found.
- bards.ai, OpenAI Privacy Filter and Presidio find personal data in text. They are not whole programs for removing it from a document.
- In PrivacyBench+ messages, DocPII, Universal NER and, by a hair, Robust-PII, another program did better than ours.

The whole method: [`METHODOLOGY.md`](METHODOLOGY.md).

## What is here

| | |
|---|---|
| [`data/`](data/schema.md) | the 74 documents: text, labels, PDF, scans |
| [`results/`](results/README.md) | every result as CSV |
| [`external/`](external/README.md) | other authors' sets: links, and which of their texts we measured |
| [`METHODOLOGY.md`](METHODOLOGY.md) | how it was measured and counted |
| `SHA256SUMS` | checksums of the files |

The other 94% of the documents are not published, so that no program, ours included, can be tuned to them.

## Use it with your own program

```python
import json, pathlib

for labels in pathlib.Path("data/documents").glob("*/*.json"):
    document = json.loads(labels.read_text(encoding="utf-8"))
    text = labels.with_suffix(".txt").read_text(encoding="utf-8")
    for value in document["values"]:
        print(document["id"], value["kind"], text[value["start"]:value["end"]])
```

## Licence

[CC BY 4.0](LICENSE): use the documents and the results freely and name Blackoutly (https://blackoutly.com) as the source. The licence does not cover the Blackoutly program or the sets of other authors. The names of other programs belong to their owners, who neither prepared nor approved this comparison.

Found a mistake in a label or a figure? Please open an issue.
