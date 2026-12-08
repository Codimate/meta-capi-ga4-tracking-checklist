# Server-Side Meta CAPI, GA4 & Google Ads Attribution Checklist (2026)

A step-by-step tracking and paid-acquisition hygiene checklist for D2C and B2B teams scaling **Meta Ads (Instagram & Facebook)** and **Google Search / Shopping / PMax** profitably.

Maintained by **[Wevox Digital](https://wevoxdigital.com)** ([Performance Marketing Agency](https://wevoxdigital.com/services/performance-marketing) · [Meta Ads Agency](https://wevoxdigital.com/services/meta-ads-agency) · [Google Ads Agency](https://wevoxdigital.com/services/google-ads-agency)).

---

## 1. Server-Side Meta Conversions API (CAPI)
- [ ] Configure both Browser Pixel and **Server-Side Meta CAPI** sending matching `event_id` values for clean deduplication.
- [ ] Target **Event Match Quality (EMQ) 7.5+ / 10** on `Purchase` and `Lead` events by passing hashed `em` (email), `ph` (phone), `fn`, `ln`, `fbp`, and `fbc`.
- [ ] Verify domain ownership in Meta Business Manager and prioritize primary conversion events cleanly.
- [ ] Test live checkout and lead-form submissions in **Meta Events Manager Test Events** to confirm zero duplicate firing.

## 2. Google Ads Enhanced Conversions & GTM Hygiene
- [ ] Deploy **Google Tag Manager (GTM)** with clean trigger rules for primary conversions (Purchases, Booked Calls, Qualified Forms, Click-to-Call).
- [ ] Enable **Google Enhanced Conversions** (hashed first-party email/phone) to recover cross-device attribution.
- [ ] Mark secondary micro-actions (Page Views, Scroll Depth, Time on Site) as *Secondary* so Smart Bidding optimizes strictly on real revenue or qualified leads.
- [ ] Connect **Offline CRM Conversion Imports** (HubSpot, Salesforce, Pipedrive, or Supabase) so Google and Meta learn which leads actually close.

## 3. Clean UTM Taxonomy & GA4 Reconciliation
- [ ] Standardize lowercase UTM parameters across every Meta and Google campaign (`utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`).
- [ ] Capture UTM parameters in hidden form fields and pass them straight into your CRM on every lead submission.
- [ ] Track **Blended MER (Marketing Efficiency Ratio = Total Revenue / Total Ad Spend)** alongside platform-reported ROAS in a live Looker Studio dashboard.

## 4. Paid Account Structure & Wasted-Spend Guardrails
- [ ] **Meta Ads:** Consolidate fragmented interest ad sets into clean Prospecting, Advantage+ Shopping, and Retargeting campaigns powered by weekly fresh creative sprints.
- [ ] **Google Ads:** Start with tight exact and phrase-match commercial keywords, disable auto-apply broad-match recommendations, and prune search terms weekly with upfront negative keyword lists.

---

## Want Us to Audit Your Ad Account & Tracking?
- Explore **[Performance Marketing](https://wevoxdigital.com/services/performance-marketing)**
- Explore **[Meta Ads Management](https://wevoxdigital.com/services/meta-ads-agency)** & **[Google Ads Management](https://wevoxdigital.com/services/google-ads-agency)**
- Claim a **[Free 48-Hour Loom Ad & Tracking Audit](https://wevoxdigital.com/free-audit)**
