# 0003: Post-reading tips addressed by ISBN, with holding and distribution for unregistered rights holders

- **ID**: 0003
- **Published**: 2026-12-07
- **Conceived**: 2026-12-06
- **Field**: Electronic payment and transfer (G06Q 20) / revenue distribution to rights holders of works / book identifiers (ISBN, ISO 2108)
- **License**: [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) (public domain)
- **日本語**: [README.md](./README.md) / **简体中文**: [README_CN.md](./README_CN.md)

> This document is a defensive publication. Its purpose is to make the technical ideas below public knowledge. Anyone may make, sell, modify or use them freely without permission or attribution. Examiners and applicants may cite every configuration, method and variant in this document as prior art.

## Representative drawing

![Representative drawing](./figure.svg)

FIG. 1: A reader scans the ISBN barcode 11 on the back cover of book 10 with terminal 20 and sends it to tipping server 30. The server resolves ISBN → edition → work → current rights holders and shares. If the work is registered, the tip goes to distribution ledger 35 and is added to the existing royalty settlement paid to rights holders 40. If not, it goes to holding ledger 34; at a threshold the rights holders are notified 50, and if nobody claims it by the deadline the reader is refunded 60.

## Summary

Use a book's ISBN as the payment address. Whether the reader bought the book new, second-hand or borrowed it from a library, scanning the ISBN barcode on the back cover lets them tip the people who made it, after reading. The server resolves ISBN to edition, edition to work, and work to the rights holders and shares valid **at that time**, and shows the shares to the reader before payment. Tips for ISBNs whose rights holders have not registered are held; the rights holders are notified at a threshold, and if nobody claims the money by a deadline it goes back to the reader.

## Background

- Second-hand sales and library loans pay nothing to the people who wrote the book. The proposer buys new books on a flea-market app, reads them and resells them at once, and found no way to pay the writer of a book that moved them (proposer's own account).
- Schemes already pay authors for library and second-hand reading. UK Public Lending Right (PLR) matches public-library loan data to books registered by ISBN and pays authors, illustrators, translators and others by share, capped at £6,600 a year ([British Library: PLR](https://www.bl.uk/services/plr), accessed 2026-12-07). The UK AuthorSHARE scheme, since 31 May 2021, pays authors through ALCS twice a year for sales by two used-book retailers ([IPOsgoode, 2021-06-28](https://www.yorku.ca/osgoode/iposgoode/2021/06/28/resurrecting-royalties-u-k-authors-to-be-paid-royalties-on-second-hand-book-sales/)). In both, the money comes from the state or the retailer, not from a reader choosing to pay.
- Holding tips for creators who have not joined is also public knowledge. In 2018 the Brave browser accepted and held tips for websites and YouTube channels that had not joined, emailed the WHOIS contact once about $100 had built up, and gave a 90-day claim period. British YouTuber Tom Scott objected that Brave was collecting donations in his name without consent; Brave added a "not verified" notice and said it would restrict user-funded tips to creators who opt in ([The Block, 2018-12-24](https://www.theblock.co/news/markets/2018-12-24-brave-browser-is-collecting-donations-on-your-behalf-did-you-know-5839)).

## Problems to solve

1. Give every book a tipping address, whether read new, second-hand, from a library or from the backlist, with no new printing.
2. Pay not only the writer but also translators, illustrators, editors and the publisher, by agreed shares.
3. Do not make the publisher's accounts handle every tip of a few hundred yen.
4. Let it start before rights holders register, without collecting money in someone's name without their consent (the Brave case above).

## Corrections to the original idea

The original draft (written by the proposer in a conversation with a generative AI) had the following errors or gaps. This document discloses the corrected forms.

| Original | Problem | Treatment here |
| :--- | :--- | :--- |
| Attach shares to the ISBN | An ISBN numbers an **edition and format**, not a work. Hardcover, paperback, e-book and new editions have different ISBNs, so tips for one work get split | Resolve ISBN → edition → work, and keep shares on the work (element 32) |
| Split by the existing royalty contract | A royalty *rate* (percent of list price) is not a *split*. Using a 10% royalty rate as-is sends 90% of a tip meant for the writer to the publisher | Rights holders agree a separate tipping split, shown to the reader before paying (element 33, step 4). Deriving it from royalty terms is variant V3 |
| Pay the publisher of the edition the used copy belongs to | The publisher of an old edition may no longer hold the rights after reversion or bankruptcy | Shares carry validity periods; pay whoever holds rights at the time of the tip (element 33) |
| Hold tips for unregistered ISBNs in escrow and notify to prompt registration | Nearly the same as Brave (2018), so not new, and it inherits the problem of collecting in someone's name without consent | Show "not participating" before payment, refund by default on expiry, and keep a refusal list (element 34, V6) |
| Anyone can tip using the back-cover barcode | Books without an ISBN, or older than ISBN, are out of scope. Duplicate and wrong ISBN assignments exist | State the exclusion. Catch duplicates in edition matching and send unmatched ISBNs to holding (element 32) |

## Configuration

### Overview

| Ref. | Element | Role |
| :--- | :--- | :--- |
| 10 | Book | Print or electronic |
| 11 | ISBN barcode | Back cover of a printed book; in Japan, the upper row of the two-row book JAN code |
| 12 | Entry point | Other routes that carry the ISBN (variant V1) |
| 20 | Reader's terminal | Smartphone etc. Reads the barcode with its camera or receives the ISBN from entry point 12 |
| 30 | Tipping server | Holds 31–36 below |
| 40 | Rights holders | Author 41, publisher 42, translator 43, editor/illustrator etc. 44 |
| 50 | Notification | Contacting unregistered rights holders |
| 60 | Refund | Returning expired holdings to readers |

### Tipping server 30

- **ISBN check 31**: Verifies the check digit and normalizes ISBN-10 to ISBN-13. Misreads stop here.
- **Edition/work matching 32**: Looks up bibliographic data (national bibliographies such as the National Diet Library's, publishers' records), identifies the edition and groups editions of the same work. If one ISBN maps to several works (duplicate assignment), the reader picks by title and cover, or the tip goes to holding ledger 34.
- **Rights and shares table 33**: Per work: rights holders, shares, validity period and payee. Shares are registered by agreement among the rights holders after identity checks, and are shown before the reader pays.
- **Holding ledger 34**: Accumulates, per work, tips for works with no valid row in table 33. Before payment the reader sees "the rights holders of this work have not joined; if not claimed by the deadline, you will be refunded". The rights holders' names or photos are never shown in a way that looks like they are asking for money.
- **Distribution ledger 35**: Splits tips for registered works by share after payment fees and accumulates them per rights holder.
- **Settlement export 36**: Outputs each rights holder's total on the publisher's existing royalty cycle (quarterly, half-yearly, yearly etc.) in a format that can be added to the royalty statement. Amounts below a minimum payout carry over.

### Screens on terminal 20

1. Read the ISBN.
2. Show title, cover and edition; the reader confirms the book.
3. Show shares (e.g., author 70%, translator 20%, publisher 10%; illustrative values) and fees. If not participating, show holding and refund terms.
4. Choose an amount (e.g., from ¥100; illustrative). Payment without sign-up (Apple Pay, Google Pay, QR code payments, etc.).
5. Optionally add a comment and how the book was obtained (new, second-hand, library, e-book, borrowed).

## Variants

All of the following are within the scope of this disclosure and may be combined freely.

**V1. ISBN entry points 12**
Besides back-cover barcode 11: (a) a QR code or URL containing the ISBN printed in the colophon of new books or on the last page of e-books, (b) library loan receipts or OPAC record pages, (c) the "finished" screen of reading-log apps, (d) listing pages of flea-market apps and used bookstores, (e) source links when a generative AI quotes or summarizes a book, (f) the end-of-book screen of e-readers. Every entry point carries only the ISBN, never the payee.

**V2. Why the payee is not printed**
Neither the book nor the QR code carries a bank account or payee; they carry only the ISBN. A fake QR sticker shows up as a wrong ISBN or a wrong server domain. Because nothing printed names the payee, a change of rights holder needs no reprint.

**V3. Setting shares**
(a) Rights holders agree and register a tipping-only split (default); (b) derive it from existing royalty contracts (e.g., ratio of each holder's per-copy income); (c) follow the way UK PLR allocates shares; (d) let the reader move shares within set bounds; (e) hold the shares of unregistered holders and pay registered holders' shares first.

**V4. Addresses finer than the work**
Tips per chapter or episode in e-books. In anthologies and collections, one row of table 33 per contribution.

**V5. Where holdings sit**
(a) Holding ledger 34 on the server (safeguarded as customer funds by the payment provider); (b) left in the reader's terminal or wallet until the holder registers (Brave's method, public); (c) only an authorization at tip time, captured when the holder registers.

**V6. Consent**
(a) Accept no tips for non-participating works, only count "please join" requests and pass them to the rights holders; (b) accept tips but show non-participation and refund terms before payment (default); (c) put rights holders who decline on a refusal list and stop tips to their works. In all cases, do not show the holders' names or faces in a way that looks like they are asking for money.

**V7. Notification 50 and expiry**
When holdings for a work (or a publisher prefix) pass a threshold, notify the publisher, collecting societies, or the author's public contact. On expiry: (a) refund the reader (default); (b) send to another work or fund the reader chose in advance; (c) donate to a cultural fund set in the terms.

**V8. Verifying rights holders**
(a) Publisher staff verified via the publisher prefix in the ISBN; (b) membership records of collecting societies; (c) matching to person identifiers such as ISNI; (d) a dispute period after registration during which payment is held.

**V9. Referral fee for second-hand sellers**
Used bookstores or flea-market sellers provide an entry point 12 and receive a set share of tips that pass through it.

**V10. Data**
Give rights holders tip totals by acquisition route and region. Use tips to out-of-stock or out-of-print works as evidence for reprints, e-book editions or revivals. Pass comments to rights holders; by default do not pass readers' personal data.

**V11. Other identifiers**
Instead of ISBN, use ISSN for periodicals, ISMN for printed music, ISRC for recordings, DOI for papers, ISAN for audiovisual works, or JAN/GTIN for products.

**V12. Fraud control**
Rate-limit repeated tips from the same device or payment method. Hold funds between distribution ledger 35 and settlement export 36 to cover chargebacks.

## Method

1. Reader terminal 20 obtains an ISBN from barcode 11 of book 10 or from entry point 12.
2. Server 30 checks the ISBN (31) and matches edition and work (32).
3. The server takes the row of table 33 valid at the time of the tip.
4. The terminal shows title, shares and fees (or holding and refund terms if unregistered) and takes the amount.
5. After payment, the tip goes to distribution ledger 35 if a valid row exists, otherwise to holding ledger 34.
6. When holdings pass a threshold, notify 50; once rights holders register after identity checks, move holdings to ledger 35. Refund 60 on expiry.
7. Settlement export 36 outputs each rights holder's total on the existing royalty cycle.

## Effects

- **Backlist, used and library books become addressable**: no new printing needed.
- **Reaches more than the writer**: the reader sees the split among translator, editor and publisher before paying.
- **No extra accounting**: the server batches small tips into the existing royalty settlement.
- **Can start before rights holders join, without the consent problem**: non-participation is shown, and unclaimed money returns to the reader.

## Disclosed technical features (scope of the defensive publication)

Each of the following is intended to be public knowledge on its own and in any combination.

**System**

1. A tipping system that receives a book's ISBN and an amount from a reader's terminal, identifies the work from the ISBN, and distributes the amount according to rights holders and shares registered per work.
2. The system of 1, treating the ISBN as an edition identifier and grouping ISBNs of several editions and formats of the same work into one work before distribution.
3. The system of 1, in which shares have validity periods and the amount goes to the rights holders valid at the time of the tip.
4. The system of 1, displaying shares and fees on the terminal before the reader pays.
5. The system of 1, in which the shares are agreed and registered by the rights holders separately from royalty rates.
6. The system of 1, holding per work tips for works whose rights holders and shares are not registered, notifying rights holders when holdings pass a threshold, distributing after registration, and refunding the reader if nobody registers by a deadline.
7. The system of 6, displaying non-registration and refund terms before payment, and not displaying rights holders' names or likenesses in a way that looks like they are soliciting.
8. The system of 6, keeping holdings in the reader's terminal or wallet and sending them when rights holders register.
9. The system of 1, having a refusal list that stops tips to works of rights holders who decline to participate.
10. The system of 1, outputting each rights holder's total on the publisher's existing royalty cycle in a format that can be added to the royalty statement.
11. The system of 1, in which printed matter and entry points contain only the ISBN and no payee, the payee being resolved on the server.
12. The system of 1, obtaining the ISBN from any of: a back-cover barcode, a QR code in the colophon or on the last page, a library loan receipt or OPAC, a reading-log app, a second-hand listing page, a generative AI's source link, or an e-reader's end-of-book screen.
13. The system of 1, paying a referral fee out of tips that pass through an entry point provided by a second-hand seller.
14. The system of 1, attaching acquisition route and comments to tips and providing per-route totals to rights holders.
15. The system of 1, using ISSN, ISMN, ISRC, DOI, ISAN or JAN/GTIN as the address instead of ISBN.
16. The system of 1, keeping distribution rows per chapter, episode or contribution.

**Method**

17. A method of post-reading tipping: read a book's ISBN, resolve the work and the rights holders and shares valid at the time of the tip, show the shares to the reader before payment, distribute if registered, otherwise hold and notify, and refund on expiry.
18. The method of 17, verifying registering rights holders by publisher prefix, collecting-society membership or person identifiers, and paying only after a dispute period.
19. The method of 17, using totals of tips to out-of-stock or out-of-print works to decide reprints, e-book editions or revivals.

## Open issues

What remains is mostly regulatory, not technical. None of these has been checked in this document.

- [ ] Whether holding money for unregistered rights holders in Japan counts as funds transfer business, prepaid payment instruments or deposit-taking
- [ ] Whether a tip is royalty income, sales or a gift for the rights holder (withholding tax)
- [ ] What happens when a publishing contract says nothing about income outside the contract
- [ ] How far ISBN → work matching can be automated from Japan's national bibliography
- [ ] Who bears payment fees on expiry refunds

## Reference signs

| Ref. | Name |
| :--- | :--- |
| 10 | Book |
| 11 | ISBN barcode |
| 12 | Entry point |
| 20 | Reader's terminal |
| 30 | Tipping server |
| 31 | ISBN check |
| 32 | Edition/work matching |
| 33 | Rights and shares table |
| 34 | Holding ledger |
| 35 | Distribution ledger |
| 36 | Settlement export |
| 40 | Rights holders |
| 41 | Author |
| 42 | Publisher |
| 43 | Translator |
| 44 | Editor, illustrator etc. |
| 50 | Notification |
| 60 | Refund |

## Sources

- [British Library: Public Lending Right (PLR)](https://www.bl.uk/services/plr) (accessed 2026-12-07)
- [IPOsgoode: Resurrecting Royalties: U.K. Authors to be Paid Royalties on Second-hand Book Sales, 2021-06-28](https://www.yorku.ca/osgoode/iposgoode/2021/06/28/resurrecting-royalties-u-k-authors-to-be-paid-royalties-on-second-hand-book-sales/)
- [The Bookseller: 'World first' scheme sees authors rewarded for used book sales, 2021-05-31](https://www.thebookseller.com/news/world-first-scheme-sees-authors-rewarded-used-book-sales-1261737)
- [The Block: Brave browser is collecting donations on your behalf — did you know?, 2018-12-24](https://www.theblock.co/news/markets/2018-12-24-brave-browser-is-collecting-donations-on-your-behalf-did-you-know-5839)
- [Brave: Tipping with Brave, 2019-08-01](https://brave.com/tip-with-brave/)

## License

This document is dedicated to the public domain under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
