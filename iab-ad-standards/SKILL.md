---
name: iab-ad-standards
description: Applies IAB and IAB Tech Lab standards to digital advertising work - classifies content with the IAB Content Taxonomy, audits ads.txt/app-ads.txt/sellers.json supply chain files, checks creative against ad format specs (New Ad Portfolio, VAST, Native), and reviews privacy signals (TCF, GPP). Use when working on ad ops, programmatic supply paths, ad creative specs, or brand suitability.
---

# IAB Ad Standards

The IAB and IAB Tech Lab publish the specs that hold programmatic advertising together: how content is categorized, how supply chains prove they are legitimate, how creative is built, and how consent travels with a bid request. This skill puts those specs to work on real ad ops artifacts instead of leaving you to read PDFs.

## When to Use This Skill

- Classifying pages, apps, articles, or podcast episodes into IAB Content Taxonomy categories
- Auditing an `ads.txt`, `app-ads.txt`, or `sellers.json` file for syntax errors and unauthorized resellers
- Checking whether a display, video, or native creative meets IAB format specs before trafficking it
- Reviewing viewability and measurement definitions in a campaign brief or vendor contract
- Reviewing privacy signal plumbing: TCF strings, GPP sections, and what a missing signal implies
- Building a brand safety and suitability framework for a media plan
- Onboarding to programmatic vocabulary: SSP, DSP, schain, GVL, OMID, IVT

## What This Skill Does

1. **Classifies Content**: Maps content to IAB Content Taxonomy tiers with category IDs and reasoning
2. **Audits Supply Files**: Parses `ads.txt`, `app-ads.txt`, and `sellers.json` and flags errors and risks
3. **Checks Creative Specs**: Validates dimensions, file weight, and format rules against IAB guidance
4. **Explains Measurement**: Applies MRC/IAB viewability and invalid traffic definitions precisely
5. **Reviews Privacy Signals**: Interprets TCF and GPP strings and what they permit
6. **Frames Brand Suitability**: Builds floor-vs-suitability tiers mapped to taxonomy categories

## How to Use

### Content Classification

```
Classify this article into IAB Content Taxonomy categories with IDs and confidence
```

```
Here are 40 page URLs and titles. Assign Tier 1 and Tier 2 IAB categories
to each and flag any that are brand-unsafe.
```

### Supply Chain Audits

```
Audit this ads.txt file. Flag syntax errors, duplicate entries, and any
RESELLER lines I should question.
```

```
Compare our ads.txt against this seller's sellers.json. Are the account
IDs consistent, and is the declared seller_type correct?
```

### Creative Spec Checks

```
Our display creative is 970x250, 480KB initial load, with autoplay audio.
Check it against IAB display guidance and tell me what to fix.
```

```
Review this VAST tag. Which VAST version does it require, does it carry
OMID verification nodes, and will it break on a player that dropped VPAID?
```

### Privacy Signals

```
Decode what this TCF v2.2 consent state permits: purposes 1 and 7 consented,
purpose 4 refused. Can our measurement vendor run?
```

## Reference: The Specs That Matter

### Content Taxonomy

The IAB Content Taxonomy is a hierarchical, versioned category list (v3.x is the current
generation; v2.2 is still widely deployed in legacy integrations). Categories have stable
unique IDs and up to four tiers of depth, from broad Tier 1 verticals down to specific
Tier 3/4 topics.

- Always state which version you are classifying against - IDs are not portable across versions
- Assign the most specific tier the content actually supports, then roll up
- Multiple categories are normal; rank them rather than forcing a single label
- Related taxonomies: **Audience Taxonomy** (segments), **Ad Product Taxonomy** (what is advertised)

### Supply Chain Transparency

| File | Lives at | Declares |
|---|---|---|
| `ads.txt` | `https://publisher.com/ads.txt` | Who may sell this site's inventory |
| `app-ads.txt` | Developer site listed in the app store | Who may sell this app's inventory |
| `sellers.json` | `https://exchange.com/sellers.json` | Who the exchange's sellers are |
| SupplyChain object | In the bid request (`source.ext.schain`) | The hops a bid actually took |

**`ads.txt` line format:** `<exchange domain>, <publisher account ID>, <DIRECT|RESELLER>, <certification authority ID>`

The fourth field (typically a TAG-ID) is optional but expected from established partners.
Supported variables include `CONTACT`, `SUBDOMAIN`, `OWNERDOMAIN`, `MANAGERDOMAIN`, and
`INVENTORYPARTNERDOMAIN`.

**What to flag in an audit:**

- Malformed lines, stray whitespace in account IDs, and smart quotes pasted from a doc
- Duplicate `(domain, account ID)` pairs with conflicting `DIRECT`/`RESELLER` types
- `DIRECT` claimed for a partner you have no direct contract with - this is the high-risk case
- Long tails of `RESELLER` lines nobody can account for; each one is a resale path
- Account IDs that do not appear in the exchange's `sellers.json`
- `sellers.json` entries marked `is_confidential` where you expected a named seller

**`sellers.json` fields:** `seller_id`, `name`, `domain`, `seller_type`
(`PUBLISHER`, `INTERMEDIARY`, or `BOTH`), `is_confidential`, `is_passthrough`.

**SupplyChain object:** an ordered list of `nodes` (each with `asi`, `sid`, `hp`, optional
`rid`) plus a `complete` flag. `complete: 1` asserts every hop from publisher to bidder is
present. A `complete: 0` chain, or a chain whose `sid` values do not match the corresponding
`ads.txt` account IDs, is the signal worth chasing.

### Creative Formats

- **New Ad Portfolio**: aspect-ratio-based flexible sizing (1:1, 6:5, 4:1, 2:3, 9:16 and
  friends) rather than a fixed pixel-size catalog, so creative reflows across viewports
- **LEAN principles**: Light, Encrypted, AdChoices-supported, Non-invasive - the baseline
  the portfolio is built on
- **File weight**: IAB HTML5 guidance centers on a 150 KB initial load budget, with
  subsequent polite loading after the host page's `load` event
- **Audio**: user-initiated only; no autoplay with sound
- **VAST 4.x** (video): separates the media file from verification and interactivity.
  VAST 4.1+ carries OMID verification nodes; VPAID is deprecated, with **SIMID** for
  interactivity and **OMID** for measurement as its replacements. **VMAP** schedules ad
  breaks around content.
- **OpenRTB Native 1.2**: assets-based - title, data, image, and video assets with
  declared types, assembled by the publisher's own template
- **OMID / Open Measurement SDK**: one viewability and verification interface across
  in-app inventory, so each vendor does not need its own SDK

### Measurement

MRC/IAB **viewable impression** thresholds:

| Format | Pixels in viewport | Continuous duration |
|---|---|---|
| Display | ≥ 50% | ≥ 1 second |
| Large display (≥ 242,500 px) | ≥ 30% | ≥ 1 second |
| Video | ≥ 50% | ≥ 2 seconds |

Viewable is not the same as viewed, and neither is the same as an audible or completed view.
Insist that a brief say which one it means.

**Invalid traffic (IVT)** splits into General IVT (known bots, data-center traffic, crawlers -
filtered by lists) and Sophisticated IVT (hijacked devices, falsified geo, ad stacking -
requires analytics to detect). Vendor claims about "fraud" should be read against which of
the two they actually address.

### Privacy Signals

- **TCF v2.2** (IAB Europe): a TC string encoding consent and legitimate-interest state per
  purpose and per vendor against the Global Vendor List (GVL). v2.2 removed legitimate
  interest as an available legal basis for Purposes 3-6, tightened vendor disclosures, and
  required withdrawal of consent to be as easy as giving it.
- **GPP** (Global Privacy Platform, IAB Tech Lab): a container carrying section strings for
  multiple jurisdictions in one signal - the EU TCF section, US national and state sections,
  and others. The older US Privacy String (`1YNN`) has been sunset in favor of GPP's US
  sections.
- **Global Privacy Control (GPC)**: a browser-level opt-out signal, legally recognized in
  several US states. It is not an IAB spec, but it arrives alongside these and must be honored.
- **MSPA**: the Multi-State Privacy Agreement, the contractual layer that GPP US sections
  are designed to carry signals for.

Treat a missing or unparseable signal as no consent, not as consent. When a string is absent,
say so plainly rather than assuming a default.

### Brand Safety and Suitability

Safety and suitability are different questions. **Safety** is the floor: content no advertiser
should appear beside. **Suitability** is per-advertiser: content that is fine for one brand and
wrong for another, usually expressed in tiers (high/medium/low risk) over the same category set.

The GARM Brand Safety Floor and Suitability Framework is the vocabulary most media plans still
use for this, even though GARM itself was discontinued in 2024. Map its categories onto IAB
Content Taxonomy IDs so the framework is enforceable by the classifier you actually run.

## Example

**User**: "Audit this ads.txt for our site."

```
google.com, pub-1234567890123456, DIRECT, f08c47fec0942fa0
rubiconproject.com, 12345, DIRECT, 0bfd66d529a55807
rubiconproject.com, 12345, RESELLER, 0bfd66d529a55807
appnexus.com, 9876 , DIRECT
openx.com, 540123456, RESELLER, 6a698e2ec38604c6
somenetwork.biz, 44821, DIRECT
CONTACT=adops@example.com
```

**Output**:
```
# ads.txt Audit - example.com

7 lines parsed, 6 seller records, 1 variable.

## Errors

1. Line 4 - appnexus.com, 9876 , DIRECT
   Trailing space inside the account ID field ("9876 "). Some crawlers
   read this as account "9876 " and fail to match your AppNexus seat.
   Also missing the certification authority ID.
   Fix: appnexus.com, 9876, DIRECT, f5ab79cb980f11d1

## Conflicts

2. Lines 2-3 - rubiconproject.com, 12345 declared both DIRECT and RESELLER
   with the same account ID. Buyers reading this cannot tell whether the
   seat is a direct relationship. Pick one. If Rubicon both sells your
   inventory directly and resells it through partners, that is two
   different account IDs, not two types on one.

## Risks

3. Line 6 - somenetwork.biz, 44821, DIRECT
   No certification authority ID, an unfamiliar TLD, and DIRECT claimed.
   DIRECT is the strong claim: it asserts a contract with you.
   Action: confirm the contract exists. If nobody on the team recognizes
   this partner, remove the line - a stale DIRECT entry is exactly the
   opening domain spoofers look for.

4. Line 5 - openx.com RESELLER with no matching context
   Legitimate format, but verify account 540123456 appears in
   openx.com/sellers.json and that its seller_type is INTERMEDIARY.

## Clean

- google.com, pub-1234567890123456, DIRECT - well formed, cert ID present
- CONTACT variable present and valid

## Recommended file

google.com, pub-1234567890123456, DIRECT, f08c47fec0942fa0
rubiconproject.com, 12345, DIRECT, 0bfd66d529a55807
appnexus.com, 9876, DIRECT, f5ab79cb980f11d1
openx.com, 540123456, RESELLER, 6a698e2ec38604c6
CONTACT=adops@example.com

Two lines pulled pending verification (rubiconproject RESELLER duplicate,
somenetwork.biz). Re-add them once the contracts are confirmed.
```

## Tips

- **Name the spec version every time.** "IAB category 483" is meaningless without knowing
  whether it is Content Taxonomy v2.2 or v3.1. Taxonomy IDs are not stable across versions.
- **`DIRECT` is a claim about a contract.** Every `DIRECT` line should trace to a signed
  agreement somebody can produce. Treat unrecognized `DIRECT` entries as urgent, not cosmetic.
- **Prune, don't accumulate.** `ads.txt` files grow as partners come and go. A line for a
  partner you stopped working with two years ago is still an authorization.
- **Check `app-ads.txt` placement.** It goes on the developer website listed in the app store
  listing, not inside the app or on a marketing microsite. Wrong location means unauthorized.
- **Distinguish viewable from viewed.** A 50%/1-second viewable impression is a low bar. If a
  brief says "viewed", find out which definition is being priced.
- **Read a vendor's "fraud" claim as GIVT or SIVT.** Datacenter filtering is table stakes;
  SIVT detection is the expensive part.
- **Never infer consent from silence.** Missing TC string, unparseable GPP section, absent
  vendor entry - all mean no permission, and the correct output is to say the signal is missing.
- **Verify against the live spec before shipping.** These standards version regularly. For
  anything going to production, confirm current details at
  [iabtechlab.com/standards](https://iabtechlab.com/standards/) rather than trusting a summary.

## Common Use Cases

- Quarterly `ads.txt` and `sellers.json` hygiene review for a publisher
- Classifying a content archive so brand suitability rules can be enforced programmatically
- Pre-flight creative QA before a campaign traffics
- Translating a client's brand safety wishlist into enforceable taxonomy categories
- Diagnosing why a supply path shows `complete: 0` in the SupplyChain object
- Explaining to a non-technical stakeholder what a consent string actually permits
- Reviewing an RFP or vendor contract for vague measurement definitions
