# Trinidad and Tobago law: court decisions

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Trinidad and Tobago's case law, which global-law reads at `trinidad-and-tobago/national/caselaw/`.

Judgments of the Court of Appeal and the High Court of Justice of Trinidad and Tobago as published by the Judiciary of Trinidad and Tobago (Court Library Services Unit, webopac.ttlawcourts.org and the judgments table on ttlawcourts.org), and judgments of the Judicial Committee of the Privy Council on appeal from Trinidad and Tobago (jcpc.uk). One file and one commit per judgment, in the order the judgments were delivered, each commit dated the day of delivery and credited to the court. The text is the text layer of the court's PDF; for PDFs that are scans without a text layer it is text by OCR (Tesseract), stated in the file's `text_source` and the commit's `Text-source`, and only kept when it passes a quality check. Protected matters (minors, family, sexual offences, mental health, asylum) are left out. Layout: `<court>/<year>/<file>.md`, each with YAML front matter (court, date, number, url, source).

Currently: 10,090 judgments from 1900-01-01 to 2026-12-09 (58.9% of the 17,122 judgment records in the Judiciary's library catalogue); 784 held back as protected.

| Court | Judgments here |
|---|---:|
| Judicial Committee of the Privy Council | 185 |
| Court of Appeal of Trinidad and Tobago | 1,890 |
| High Court of Justice of Trinidad and Tobago | 7,978 |
| Judiciary of Trinidad and Tobago | 37 |
