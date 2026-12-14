# Georgia law: court decisions

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Georgia's case law, which global-law reads at `georgia/national/caselaw/`.

Decisions of Georgia's higher courts, with the text each court publishes:

- Constitutional Court of Georgia (საქართველოს საკონსტიტუციო სასამართლო): the judicial acts in the Court's own register, constcourt.ge (decisions, rulings and records of the Plenum and the Boards, with judges' dissenting and concurring opinions), 1996 onwards. The parties' filings the register also lists (constitutional claims and submissions, amicus curiae briefs) are not decisions and are left out.
- Supreme Court of Georgia (საქართველოს უზენაესი სასამართლო): the Court's decision search, supremecourt.ge (administrative, civil and criminal chambers).
- Tbilisi and Kutaisi Courts of Appeal: the open-decisions register of the courts' case-management system, ecd.court.ge (published 2018-2020).

One file per decision and one commit per decision, in decision-date order across the courts, dated the day the decision was made. The courts anonymise private parties before publication. Protected matters (minors, family, sexual offences, health, asylum) are left out. Layout: `<court>/<year>/<case-number>.md`, each with YAML front matter (court, date, number, url, source).

Currently: 73,841 decisions published, made up to 2026-12-14 (72.17% of the 102,318 decisions the three registers list: Constitutional Court 1,903, Supreme Court 88,523, courts of appeal 11,892); 19,326 held back as protected. Years are added once all three registers have been read through them, so the count grows in date order.
