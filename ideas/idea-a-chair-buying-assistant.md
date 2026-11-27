# Idea A: office-chair buying assistant

**Author:** Mohan (@akpmohan07)
**Track:** 01 The Better Buy

**One sentence:** A first-time buyer goes from "I don't know what matters" to "this chair, here's why, here's the best price".

**Who it helps:** someone buying their first proper office chair, with no idea of the technical specs.

**Problem:** they don't know which features matter (seat depth, lumbar adjustment, armrests, mesh or foam, weight rating). Star ratings on shop pages are noisy and partly fake, so they filter by price and stars, and regret it.

**What changed:** they choose on the 5 features that matter, with each shortlisted chair scored from real users' experience.

**Demo flow:**
1. Learn: pick "office chair" and see the 5 features that matter, each explained in one line.
2. Compare: 2–3 shortlisted chairs scored on those features from YouTube reviews/comments and Reddit, with quotes as proof.
3. Decide (stretch): best total price for the winner, including delivery, plus any promo code.

**Data:** one category, real products; reviews fetched once and saved, so the demo never depends on live scraping. AI analysis runs live with the saved result as a fallback.

**Risks:** YouTube needs an API key; Reddit needs an app login and is rate-limited; Amazon blocks scraping and promo codes have no reliable source, so step 3 is a stretch goal. Three problems in about 2 hours is a lot.
