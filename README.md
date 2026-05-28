# OLX Jobs Scraper

Extract structured job data from **7 OLX country sites** — [olx.pl](https://olx.pl) (Poland), [olx.ro](https://olx.ro) (Romania), [olx.pt](https://olx.pt) (Portugal), [olx.ua](https://olx.ua) (Ukraine), [olx.uz](https://olx.uz) (Uzbekistan), [olx.bg](https://olx.bg) (Bulgaria), and [olx.kz](https://olx.kz) (Kazakhstan). Pick country via input. City names work in local Cyrillic or Latin transliteration (Київ/Kyiv, София/Sofia, Алматы/Almaty). Structured salary, GPS, contract type, work mode, experience, employer, and incremental change tracking.

**[OLX Jobs Scraper on Apify →](https://apify.com/blackfalcondata/olx-jobs-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by 🌍 country, 📝 description format, and more.

**Detail enrichment** — Fetch full job descriptions, salary data, employer profiles for each listing.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run repost detection across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per listing to control output size and cost.

**Result cap** — Stop after N listings (up to 1.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from any of the 7 OLX country sites on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data across OLX's Polish, Romanian, Portuguese, Ukrainian, Uzbek, Bulgarian, and Kazakh job markets.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**Compensation benchmarking**
Aggregate salary ranges across roles, industries, and locations in 7 Central/Eastern European and Central Asian markets to inform pricing decisions, hiring plans, or candidate negotiations.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "maxResults": 50,
  "includeDetails": true
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `country` | enum | `"PL"` | OLX country site to scrape. |
| `query` | string | — | Keyword(s) (e.g. "developer", "programista", "vânzător"). Use JSON array ["q1", "q2"] to iterate multiple keywords. Leave empty to browse all postings in the chosen category. |
| `startUrls` | array | `[]` | Paste country-specific OLX job search URLs (e.g. olx.pl/praca/..., olx.ro/locuri-de-munca/..., olx.ua/uk/rabota/...). Each URL becomes its own task; results merged + deduped across all URLs. |
| `categoryId` | string | — | OLX category ID. PL/RO use parent ID 4, PT uses 190; UA/UZ/BG/KZ have fragmented taxonomy with multiple jobs subcategory IDs (the actor fans out across them automatically). Use JSON array to iterate multiple. Subcategory IDs (e.g. 2515 = IT on olx.pl) extend coverage beyond the 1000-offer cap per category. Leave empty for the country's default jobs scope. |
| `cityId` | integer | — | OLX numeric city ID (e.g. 17871=Warszawa, 1=Bucuresti, 268=Київ, 4=Toshkent, 8771=София, 1=Алматы). Trump card — when set, cityName, lat/lon, and country are ignored. City IDs are country-scoped — pair with the matching country. Most users should leave this empty and use cityName instead. |
| `cityName` | string | — | City name in local script or Latin (e.g. "Warszawa", "Bucuresti", "Київ" / "Kyiv", "Toshkent", "София" / "Sofia", "Алматы" / "Almaty"). Resolved to OLX city ID via the chosen country's dictionary. Country-aware transliteration handles Cyrillic (Ukrainian National 2010, Bulgarian Streamlined 2009, Russian + Kazakh for KZ). Ignored if cityId is set. |
| `lat` | number | — | GPS latitude. Pair with lon. Ignored if cityId or cityName is set. Resolved to nearest known OLX city by GPS-bbox or distance tiers (5/20/50km). |
| `lon` | number | — | GPS longitude. Pair with lat. |
| `radiusKm` | integer | — | Search radius in kilometers around the resolved city. 0–500. OLX-native unit. Mutually exclusive with radiusMiles. |
| `radiusMiles` | integer | — | Search radius in miles. Converted to OLX km internally. Mutually exclusive with radiusKm. |
| `allowLowConfidence` | boolean | `false` | When true, accept fuzzy-match or GPS-within-50km city resolutions instead of failing. Default false (fail loudly to prevent silent wrong-city results). |
| `compactKeepResolvedLocation` | boolean | `false` | By default, compact mode omits resolvedLocation. Set true to keep it for audit even in compact output. |
| `distance` | integer | — | Legacy distance field in km. Deprecated — use radiusKm instead. Kept for back-compat with existing runs. |
| `maxResults` | integer | `50` | Maximum total items to emit (0 = unlimited). API hard-caps at 1000 per categoryId. |
| `maxPages` | integer | `0` | Cap pagination at this many SERP pages (0 = unlimited). |
| `includeDetails` | boolean | `false` | No-op for this actor — OLX SERP already returns full job data identical to detail endpoint. Kept for input-schema compatibility. |
| `includeKeywords` | object | — | Post-fetch filter: only emit jobs whose title or description contains at least one of these keywords. Example: { "keywords": ["react", "node"], "matchTitle": true, "matchDescription": true }. |
| `excludeKeywords` | object | — | Post-fetch filter: drop jobs whose title or description contains any of these keywords. Same shape as includeKeywords. |
| `fromDate` | string | — | ISO date (YYYY-MM-DD) — drop jobs posted before this date. |
| `toDate` | string | — | ISO date (YYYY-MM-DD) — drop jobs posted after this date. |
| `maxAgeMinutes` | integer | `0` | Drop jobs older than N minutes (0 = no limit). Useful for tight monitoring loops. |
| `customFilters` | array | `[]` | Array of {field, op, value} rules applied to each output record. Operators: includes, notIncludes, equals, notEquals, gt, gte, lt, lte. |
| `descriptionMaxLength` | integer | `0` | Truncate description to N chars. 0 = no truncation. |
| `descriptionFormat` | enum | `"all"` | `all` keeps every variant (default). `text` / `html` / `markdown` keep only one. |
| `compact` | boolean | `false` | Emit only core fields (for AI-agent / MCP workflows). |
| `excludeEmptyFields` | boolean | `false` | Drop null / empty-string / empty-array fields from each record. |
| `incrementalMode` | boolean | `false` | Track changes between runs. Compares prior state and emits only NEW / UPDATED / EXPIRED entries. |
| `stateKey` | string | — | Stable identifier for the tracked search universe. Auto-generated if empty. |
| `emitUnchanged` | boolean | `false` | Also emit unchanged jobs (incrementalMode only). |
| `emitExpired` | boolean | `false` | Also emit expired jobs (incrementalMode only). |
| `skipReposts` | boolean | `false` | Skip jobs whose content matches an expired job from a prior run. |
| `telegramToken` | string | — | Bot token from @BotFather. |
| `telegramChatId` | string | — | Chat or channel ID. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API token. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID. |
| `whatsappTo` | string | — | Recipient phone in E.164 without +. |
| `webhookUrl` | string | — | Receives JSON POST with {metadata, items} after each run. |
| `webhookHeaders` | object | — | Custom headers, e.g. {"Authorization":"Bearer ..."}. |
| `notificationLimit` | integer | `5` | Maximum jobs per notification message. |
| `notifyOnlyChanges` | boolean | `false` | In incremental mode, only notify for NEW + UPDATED. |
| `includeRunMetadata` | boolean | `false` | Add matchedStartUrls provenance to each record (when startUrls mode). |

---

## Output fields

Every listing returns the same 83-field schema. Missing values are `null` — never omitted.

- `jobId`
- `olxId`
- `title`
- `portalUrl`
- `externalUrl`
- `description`
- `descriptionText`
- `descriptionHtml`
- `descriptionMarkdown`
- `descriptionLength`
- `datePosted`
- `lastRefreshedAt`
- `pushedAt`
- `expiresAt`
- `categoryId`
- `categoryType`
- `locationCity`
- `locationCityId`
- `locationRegion`
- `locationRegionId`
- `latitude`
- `longitude`
- `isBusinessAccount`
- `listingStatus`
- `offerType`
- `isFeatured`
- `isUrgent`
- `isTopAd`
- `promotionOptions`
- `contactPhoneAvailable`
- `contactChatEnabled`
- `companyId`
- `companyName`
- `companyLegalName`
- `companyLogo`
- `companyBannerUrl`
- `companyAbout`
- `companyJoinedAt`
- `companyLastSeenAt`
- `companyIsB2C`
- `partnerSource`
- `contractType`
- `workHours`
- `experienceLevel`
- `salaryMin`
- `salaryMax`
- `salaryCurrency`
- `salaryPeriod`
- `salaryGross`
- `salaryArranged`
- `salaryVisible`
- `workplaceMode`
- `isManagerRole`
- `isSeniorFriendly`
- `isRemoteRecruitment`
- `availabilityHours`
- `specialRequirements`
- `isUkrainianFriendly`
- `countryJob`
- `remunerationSystem`
- `requiredPermissions`
- `transportRange`
- `companyCar`
- `industry`
- `drivingLicense`
- `extractedEmails`
- `extractedPhones`
- `extractedUrls`
- `socialProfiles`
- `changeType`
- `firstSeenAt`
- `lastSeenAt`
- `previousSeenAt`
- `expiredAt`
- `isRepost`
- `repostOfId`
- `repostDetectedAt`
- `resolvedLocation`
- `searchQuery`
- `scrapedAt`
- `source`
- `contentQuality`
- `detailFetched`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "jobId": "2cf1babfbde743d31f7ee9ad85972264281d49c0c055baf28e967cb6e3a54579",
  "olxId": 1060172890,
  "title": "Kelner do restauracji włoskiej Trattorii Prima Pasta na Placu Wilsona",
  "portalUrl": "https://www.olx.pl/oferta/praca/kelner-do-restauracji-wloskiej-trattorii-prima-pasta-na-placu-wilsona-CID4-ID19KnoK.html",
  "externalUrl": null,
  "description": "Witaj!NA POCZĄTEK TROCHĘ O NAS:ITALIAN COCKTAIL BAR by Trattoria Prima Pasta na Żoliborzu, to miejsce gdzie oprócz wysokiej jakości dań serwujemy zarówno cocktaile autorskie jak i …",
  "descriptionText": "Witaj!NA POCZĄTEK TROCHĘ O NAS:ITALIAN COCKTAIL BAR by Trattoria Prima Pasta na Żoliborzu, to miejsce gdzie oprócz wysokiej jakości dań serwujemy zarówno cocktaile autorskie jak i …",
  "descriptionHtml": "<p>Witaj!</p><p><strong>NA POCZĄTEK TROCHĘ O NAS:</strong></p><p><strong>ITALIAN COCKTAIL BAR</strong> by <strong>Trattoria Prima Pasta</strong> na Żoliborzu, to miejsce gdzie opró…",
  "descriptionMarkdown": "Witaj!\n\n**NA POCZĄTEK TROCHĘ O NAS:**\n\n**ITALIAN COCKTAIL BAR** by **Trattoria Prima Pasta** na Żoliborzu, to miejsce gdzie oprócz wysokiej jakości dań serwujemy zarówno cocktaile …",
  "descriptionLength": 1542,
  "datePosted": "2026-03-12T00:17:37+01:00",
  "lastRefreshedAt": "2026-05-19T23:26:27+02:00"
}
```

*Truncated — full records contain 83 fields. See Output fields for the complete schema.*

**[Try OLX Jobs Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/olx-jobs-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.005 |
| Result | $0.0015 |

See the [actor on Apify](https://apify.com/blackfalcondata/olx-jobs-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape OLX jobs?**
Use this actor on Apify to extract structured job data from any of the 7 supported OLX country sites (olx.pl, olx.ro, olx.pt, olx.ua, olx.uz, olx.bg, olx.kz). Pick the country, configure your search query and filters, then click Start — no coding required.

**Which OLX countries are supported?**
Poland (olx.pl), Romania (olx.ro), Portugal (olx.pt), Ukraine (olx.ua), Uzbekistan (olx.uz), Bulgaria (olx.bg), and Kazakhstan (olx.kz). City names work in local Cyrillic or Latin — type "Київ" or "Kyiv", "София" or "Sofia", "Алматы" or "Almaty".

**How do I get OLX data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape OLX?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check the relevant OLX country site's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [StepStone Scraper](https://apify.com/blackfalcondata/stepstone-scraper?fpr=1h3gvi) — Job listings from 18 European portals
- [Indeed Job Scraper](https://apify.com/blackfalcondata/indeed-job-scraper?fpr=1h3gvi) — Indeed job listings with salary data
- [Glassdoor Job Scraper](https://apify.com/blackfalcondata/glassdoor-job-scraper?fpr=1h3gvi) — Glassdoor listings with company ratings
- [Arbeitsagentur Scraper](https://apify.com/blackfalcondata/arbeitsagentur-scraper?fpr=1h3gvi) — Germany's official job portal (1M+ listings)
- [SEEK Scraper](https://apify.com/blackfalcondata/seek-scraper?fpr=1h3gvi) — Australia & NZ's largest job board
- [Naukri Scraper](https://apify.com/blackfalcondata/naukri-scraper?fpr=1h3gvi) — India's largest job portal

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [OLX Jobs Scraper](https://apify.com/blackfalcondata/olx-jobs-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 05*
