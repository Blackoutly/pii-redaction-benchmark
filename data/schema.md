# The documents

| Folder | What it holds |
|---|---|
| `documents/<country>/<id>.txt` | the text (UTF-8) |
| `documents/<country>/<id>.json` | the labels |
| `digital/<country>/<id>.pdf` | the same document as a PDF with text |
| `scanned/good/`, `scanned/medium/`, `scanned/poor/` | the same pages as images, made by a program to look scanned well, moderately well and poorly |

The country is given by its two-letter code; `gb` is the United Kingdom.

## Labels

```json
{"id": "claude-lt-a-13", "country": "lt", "values": [{"start": 146, "end": 160, "kind": "COMPANY"}]}
```

`start` and `end` count the characters of the text from 0; `end` is not included.

## Kinds

| Kind | What it is | Values here | Documents | Countries |
|---|---|---:|---:|---:|
| `NAME` | names of people | 293 | 74 | 27 |
| `PERSONAL_CODE` | national identity numbers | 34 | 24 | 22 |
| `BIRTH_DATE` | dates of birth | 23 | 23 | 22 |
| `ID_DOCUMENT` | passports, identity cards, permits, licences | 27 | 24 | 24 |
| `PHONE` | telephone numbers | 27 | 20 | 19 |
| `EMAIL` | e-mail addresses | 33 | 26 | 25 |
| `ADDRESS` | postal addresses | 33 | 30 | 26 |
| `LOCATION` | coordinates | 16 | 13 | 13 |
| `IBAN` | bank accounts | 29 | 23 | 19 |
| `CARD` | payment cards | 41 | 29 | 25 |
| `AMOUNT` | amounts of money | 256 | 56 | 27 |
| `INVESTOR_ID` | investment accounts | 34 | 20 | 19 |
| `COMPANY` | names of companies | 75 | 53 | 27 |
| `COMPANY_CODE` | company registration numbers | 25 | 16 | 16 |
| `VAT_CODE` | VAT numbers | 24 | 13 | 13 |
| `PROPERTY` | land and building numbers | 23 | 14 | 14 |
| `PLATE` | vehicle plates | 45 | 27 | 26 |
| `VIN` | vehicle identification numbers | 42 | 27 | 26 |
| `CUSTOMS` | customs numbers (MRN, EORI) | 30 | 21 | 18 |
| `CUSTOMER_NO` | customer numbers | 41 | 29 | 27 |
| `USERNAME` | user names | 38 | 14 | 14 |
| `PATIENT_NO` | patient numbers | 19 | 16 | 16 |
| `HEALTH` | illnesses, medicines, test results | 90 | 20 | 17 |
| `BIOMETRIC` | DNA profile, fingerprint code, height, eye colour | 58 | 22 | 22 |
| `BELIEF` | religion, political opinion, membership, origin | 41 | 17 | 15 |
| `JOB_TITLE` | posts and professions | 204 | 74 | 27 |
| `SECRET` | passwords and access keys | 42 | 13 | 13 |
| `TECH_ID` | IP and MAC addresses, device numbers | 46 | 20 | 20 |
| `DATE` | all other dates | 251 | 74 | 27 |

`DATE` is not counted in the results: dates that say nothing about a person are switched off when Blackoutly is installed.

The labels were made together with the texts and may hold mistakes. Numbers with check digits are built to be valid, but they belong to nobody we know of; a match with a real one is a coincidence.
