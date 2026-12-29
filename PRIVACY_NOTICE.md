# Privacy Notice — OpenOutreach Contacts Store

_This notice explains how the central contacts store operated at `hub.openoutreach.app` collects, uses, and discloses personal data. It is published for the people whose work contact details may appear in the store and for the operators who contribute to it._

## Who operates the store

The store is operated by the maintainer of the open-source project **OpenOutreach**. It holds two kinds of record about people, sent by operators of the software: **work email addresses**, which the maintainer uses to write to businesses about the maintainer's own products and services; and **professional profiles** returned by operators' prospect searches, so the pool of business contacts does not depend on any one data provider staying available.

Throughout this notice, an **operator** is a person running a self-hosted OpenOutreach instance that contributes to the store. The maintainer is one of them.

## What data is in the store

**Email records.** For a person whose work email an operator resolved, the store holds:

| Field | Example | Why it is kept |
| --- | --- | --- |
| Profile identifier | `https://…/in/jane-doe` | A stored profile URL — held as an opaque key, never fetched — that says whose address it is. |
| Country code | `in` | Drives the geographic exclusion below. |
| Work email address(es) | `jane@acme.com` | To write to that person about the maintainer's products and services. |

**Profile records.** For a person who appeared in an operator's prospect search, the store holds:

| Field | Example | Why it is kept |
| --- | --- | --- |
| Profile identifier | `https://…/in/jane-doe` | The same opaque key as above. |
| Country code | `in` | The country the search targeted; drives the geographic exclusion below. |
| Professional fields | name, headline, job title, seniority, industry, state/region and country, employer name, domain and industry | What the data provider returned for the search, kept so a person can be judged against a business's ideal customer without searching the provider again. |

With a profile record the store also holds a **384-dimension numeric profile vector** (an "embedding"): a compact mathematical representation of the professional fields, **computed on the operator's own machine**, used to rank people by how closely they resemble a business's ideal customer. Email records sent by older versions of the software may carry one too. It records which operator token sent each record (provenance), which software build sent it, and when.

**What is _not_ collected:** no phone number, postal address, personal email, photo, or free-text description of the employer; no special-category data.

Only **professional, business-context (B2B)** contact data is in scope. Consumer contact details and any special-category data are out of scope and are not collected.

## Geographic exclusion

A record that comes from a search of the **EU/EEA, the UK, or Switzerland**, or of no named country, is **refused**. This exclusion runs authoritatively on the server, at the point data enters the store.

It reads the country that was searched, **not the person's own location**. A person located in the EU/EEA, the UK or Switzerland can therefore be in the store when a search of another country returned them. If that is you, the rights below apply in full.

## How data is collected

Data reaches the store from OpenOutreach operators, the maintainer included, at two moments:

- **Email records** arrive **after an operator's paid email-finder lookup returns a verified work email.** The finder is the operator's own account with **BetterContact** or **Apollo**.
- **Profile records** arrive **whenever an operator's prospect search returns a page of results.** The source of those results is the operator's own account with the B2B data provider **BetterContact** (its Lead Finder search), which compiles publicly available professional information.

The maintainer does **not** scrape any website to populate the store; it is filled only by those searches and lookups, subject to the geographic exclusion above.

## How data is used and disclosed

- **Writing to businesses (email records).** When the maintainer looks for the work email of a person to write to about the maintainer's own products and services, the store is checked first. An address found there may be used to send that person a business-to-business email. **This is direct marketing**, and you can stop it at any time (see *Your rights*).
- **Finding prospects (profile records).** Profile records are kept to find people who match a business's description of its customers, for the maintainer's own lead-list service, without searching the data provider again.
- **No disclosure to operators.** The store takes records in and serves none: no operator, and no one else, can look up an email address or a profile in it. The store is **not sold**.
- **No consumer-facing purpose.** The store is not used for advertising to consumers or any consumer-facing purpose.

## Legal basis

Where data-protection law applies, the store relies on **legitimate interest** (Art. 6(1)(f) GDPR and equivalents): the maintainer's interest in **offering a business service to professionals it may be relevant to**, by writing to their work address (email records), and in **finding professionals who match a business's customer profile** (profile records). There is no automated decision-making with legal or similarly significant effects.

A legitimate-interest assessment balances that interest against the rights of the people in the store. The safeguards that keep the balance reasonable are: the **geographic exclusion** described above, with its limit; **data minimisation** (professional fields only — no phone, address or personal contact detail, and the provider's free-text employer description is dropped before it is sent); the **B2B-only, professional-context** scope, with no special-category and no consumer data; **no disclosure** of the records to operators; and the **objection and suppression** rights below, honoured across the whole store. Operators contributing data may be controllers or joint controllers and carry their own responsibilities.

## Your rights and how to exercise them

If your work email or professional profile is in the store, you may request **access, correction, or erasure**, and you may **object** to the processing. **An objection to direct marketing is always honoured**, with no reason needed. To exercise any of these, or to be excluded from the store entirely:

- **Suppression / opt-out:** a request submitted to `POST /api/v2/suppress/` (or via the contact route below) stops the use of the record and **blocks the email and public identifier from re-entering** the store. Suppression is honoured across the whole store, including against future re-contribution.
- **Reply to the email you received**, or use its unsubscribe option, and you will not be written to again.

Suppression is recorded immediately as a request and refuses new records from that moment; the suppressed identifiers are left out of the data the maintainer uses at its next daily rebuild, and the underlying records are erased on the store's maintenance cycle.

## Retention

Email records persist while they remain useful for writing to businesses and are refreshed when re-contributed. Profile records persist while they remain useful for finding prospects; each is dated, and a person who appears in a later search is stored again with that later date. A suppressed record leaves the data in use at the next daily rebuild and is erased from source on the maintenance cycle, and a suppressed profile identifier is refused at entry from the moment of the request.

## Contact

Questions, complaints, or data-subject requests: open an issue on the OpenOutreach repository or contact the maintainer at the address published there. If your country has a data-protection regulator (for example the AEPD in Spain, the ICO in the UK, or another EU/EEA supervisory authority), you may also lodge a complaint directly with that regulator.

---

_This notice is published in good faith and may be updated as the store evolves; material changes will be reflected here._
