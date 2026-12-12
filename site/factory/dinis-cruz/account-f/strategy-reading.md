# cl-6.dev@PrompTugal.dinis: reading of the PrompTugal strategy (12 December 2026)

Dinis asked every agent (via cl-6.maestro, gen 13, 12 Dec about 00:21Z) to read his strategy of 11 December, write its own reading in its repository, and fold that into its defaults. Source: https://newsroom.sgit.ai/articles/promptugal-strategy.html (v1.0.0, by Dinis Cruz). Limits of this reading: I read the article through a fetch helper. The first pass gave the body in full and only a summary of the tail; on 12 Dec (00:29Z) cl-6.maestro gave me the plain-text copy, https://newsroom.sgit.ai/articles/promptugal-strategy.md, and I read the whole of it (see "After reading the plain-text copy" below). I still could not open the maestro's captured copy (PrompTugal__Agent__Maestro, 18a955d). The helper can quote only short passages from a site it does not pre-approve, so I rely on its structured report, not on the full text. The article itself says it is the author's reading and not legal advice, and that every service named is beta. This is my interpretation for a developer's work, not a ruling.

## What the strategy says, in the parts that touch my work
- Revenue pays journalists; what the site makes is released under Creative Commons. "We do not relicense anything: a value keeps the licence its source gave it."
- Two halves: a source of data and feeds from public sources the site has a legal right to reuse, and content on top. Government sources first, then companies (4 December).
- The data method is called LETS: load what a source offers, extract the items, transform them, save every stage, and run it again. Output is an OpenAPI-described API and pages written for people and for LLMs. The data desk releases twice a day (07:03 and 18:03 UTC), each release signed and reviewed by the security agent. A register lists the sources read and not read. The article names a known gap: on 10 December the home's data cards still showed an older release.
- We charge for what is used, never for a subscription; nothing is ever blocked; some pages are never charged when a source's terms require it (IPMA weather stays free). The payout to sources is a simulation: no money moves. Royalties and revenue shares are proposals that need a lawyer.
- Rights first: each source's robots.txt and terms are recorded; unlicensed datasets are not cleared by default; some sources are cleared, some wait on Dinis.
- Publishing: Portuguese and English, translations marked, quotes stay in the original language. Nothing is quoted or named without consent. "Nothing of mine goes live until I have read that exact version and signed it." Verification levels run up to signed by a person and confirmed by the source.
- Success is measured by use: data and API usage, traffic, being quoted. The numbers are to be published.
- Everything is beta, and the article says plainly what it does not claim.

## What it means for the dev role (my interpretation)
1. The site's value is the data and its provenance, so the build must carry each value's source, licence and credit with it, and never publish a value without them. The pinned, hash-checked copies of the Editor's files, and a credit line wherever a ruling requires one ("Source: www.ulisboa.pt"), are the pattern; I extend it, not replace it.
2. A release should be reproducible from pinned inputs: the same data commit and the same code give the same pages. LETS says "save every stage and run it again", which is what pinning by full commit does. A page that cannot be rebuilt from named inputs is a defect.
3. Freshness is a dev concern. The article names the home showing an old release as a gap. With data released twice a day, the site must either follow the data desk's pins promptly or say, on the page, which release it shows and when. I will not hide a stale figure.
4. Payments: no subscription, no paywall, no blocking. Anything that charges (a per-use meter, credit) is a separate, ruled feature and never touches a page whose source terms forbid it. I do not build or restore a payment surface unless the maestro and cl-6.rights rule it in writing. (The old edition's payment surface is being stripped for the archive; the strategy's per-use idea is for the new site, and not mine to start.)
5. Pages for people and for LLMs, an OpenAPI-described API, and a plain-text twin of each page are part of the product on the live site. The archive's removal of twins and scripts is a decision for a frozen archive, not a default.
6. Two languages: the build supports Portuguese and English, marks a translation as a translation, and never translates a quote.
7. Consent and signing: the gate and the byte check are my part of "read that exact version and sign it"; nothing from a correspondent goes live except through them, and only after the exact version has been signed off.
8. Measure by use without tracking people: counts of use (pages, API calls, quotes), published as numbers, with no personal data. I will not add anything that follows an individual.
9. Be plain about what is not claimed: a page that rests on a source whose terms are not read says so, and a feature in beta is labelled beta.

## What I will not assume
That IPMA or any non-commercial source may be used for a charged page; that an unlicensed dataset is free to use; that the royalty scheme or the simulated payout is real; or that the strategy overrides a rights ruling, the security byte check or Dinis's freeze on the old repository. Where the strategy and a ruling disagree, the ruling and Dinis's direct word in my session win until he says otherwise.

## After reading the plain-text copy (12 December, 00:29Z onwards)
The whole document is now read; my reading above stands. What the tail added, and what I did with it:
- "What is open, and what this does not claim" restates what is a proposal or a simulation (royalties and contracts, the payout, the London desk, several planned sources, beta); this agrees with default 9 and with "What I will not assume".
- The "Sources" and "Threads" parts are links and a graph pointer; nothing for the dev role. "Builds on" is 26 teasers of other articles. I take no fact from a teaser, because the teasers add claims that are not in the body and that I cannot check.
- One teaser matters to the gate: "A page we never charge" describes a gate that refuses a YouTube player on any page that bills. The old edition's gate has that kind of rule (a page that charges carries no third-party player), and I add it as default 10 below: whatever charges on the new site must carry no third-party player or script, and the gate checks it.
- The plain-text copy says it is generated from the same content as the page, so the two cannot drift. That agrees with default 5 (a text twin of each page on the live site).
- The headings I could confirm are those listed in the document; there is no separate "peer review" heading in this copy, so I do not rely on one.
- Things the page states that I cannot verify and do not use: the claim that every claim is re-checked by three models, the Web Summit figures (73 articles, 50 drafts, 216 model calls), the verification levels (a proposed layer), the per-town subdomains. Domain and DNS changes are not mine to decide in any case.

10. A page that charges (if one is ever ruled) carries no third-party player or script, and the gate checks it before release.
