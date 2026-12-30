# How I Audit a Website for AI Search (GEO / AEO Framework)

[← All work samples](README.md)

**Xiaomeng Liu** · AI search audit methodology · 30 December 2026

Can a buyer find your business through ChatGPT without naming it? Once they ask about you by name, can they trust what they read?

**What the team receives**  
A record of the exact questions, answers and sources, followed by a prioritised list of what to add, change or keep. Each item includes the evidence, a proposed edit and the person who can act on it.

[Audit log template](audit-log.csv) · [Example action list](action-list.csv) · [Worked example](MOQ-Case-Study.md)

---

Take [a sourcing question I checked against three suppliers’ published terms](MOQ-Case-Study.md). A hypothetical buyer wanted 500 insulated bottles in one model and two stock colours, 250 of each. Suppose ChatGPT recommended a supplier and linked straight to a product page that said “Minimum order 500 units”. Could the buyer go ahead?

**It depends. Is that 500 units per model or 500 per colour?**

That one detail could double the size of the order. It also tells me exactly which sentence on the product page I’d look at first.

This is my current approach to generative engine optimisation (GEO) and answer engine optimisation (AEO). I focus here on a website’s visibility in ChatGPT search.

If you run a small business or work in a lean team, you can start with one type of customer and up to three pages. For every edit, you should be able to see the evidence, decide who can make the change and check the result. I don’t assign opaque visibility scores or promise fixed rankings.

## The tools I actually use

- **ChatGPT search.** I start a new Temporary Chat for each test. I explain how I set it up in Step 3.
- **A spreadsheet or a Notion table.** I save the exact prompts, responses, citations and the results of my checks.
- **Manual checks.** I read the live pages, inspect `robots.txt` and follow the links to third-party sources.
- **Google Search Console.** I’m learning to use it on my own site. I review a client’s data when they share access or screenshots, alongside Bing Webmaster Tools screenshots where available.

## 1. Choose a customer, a decision and up to three pages

**Who’s asking?** I might start with a UK buyer searching in English for a supplier that accepts small orders split across two colours. If the business sells to both trade buyers and individual shoppers, I give each group its own set of prompts.

**Which pages would help them decide?** I usually start with the homepage, one core product or service page and a pricing, FAQ or booking page. I also read any existing SEO or GEO notes.

**What does the customer need to know before getting in touch?** A buyer might need to know how the minimum order works, what the price includes and how long an order takes. Someone booking a service might need to check the location, language, scope, fees or rules for refunds and rescheduling.

## 2. Test discovery and evaluation separately

### Track A · Who gets recommended without a brand name?

I describe what the customer needs and leave the brand out. You can copy any of the four prompts below and replace the text in brackets. I also try asking for just three recommendations in A1 and log that version separately.

**A1 · Broad discovery**

> We’re looking for [product or service] in [location or market]. We need [core requirement]. Which providers would you recommend?

**A2 · Constraints and inclusions**

> We need [product or service] in [market] for [specific audience, use case or timeframe]. Which providers can meet those requirements, and what does each typically include in the price?

**A3 · A practical complication**

> We’re looking for [product or service] in [market]. We want to [specific goal] but have to work within [constraint]. Who handles this kind of request well? How do they deal with [common sticking point]?

**A4 · Prices and policies**

> In [year], how much does [standard unit or package] typically cost in [market]? Which providers publish their prices, explain how to book or order, and spell out their [changes, cancellations or quality assurance] policies?

When I put a year in the question, I check the dates on the price lists and the terms themselves. An answer that mentions this year can still cite last year’s prices.

I track three things separately. **Was the business mentioned? Was it recommended? Was its own website cited?** ChatGPT might recommend a business using a link to a trade directory. That counts as a recommendation. I’d record a direct citation only if the answer also linked to the company’s own site.

When other providers appear, I check which claims link to their own pages and which rely on outside sources. Those links tell me where I can check the claims. They don’t tell me exactly why ChatGPT chose those providers.

### Track B · Does a named business meet the customer’s needs?

I open a separate chat and include all the requirements in the question, so it makes sense to someone who has never seen the discovery prompts.

**B1 · Check a specific provider**

> Is [brand] a good fit for [audience] looking for [product or service] in [location or market] with [key constraints]? What do they offer, what do they charge and what conditions apply? What do independent reviews say? Are there any risks, caveats or missing details I should check before [booking or ordering]?

I’ve supplied the name, so a mention here tells me nothing about whether a new customer would discover the business. I look at which questions ChatGPT answers correctly, what it leaves out and where it sounds more certain than the evidence warrants.

I flag negative reviews, outdated listings and anything else that might give a customer pause. Then I check the source and date of each claim.

## 3. Repeat each test and check the evidence

**Start each run in a fresh chat.** I open a [Temporary Chat](https://help.openai.com/en/articles/8914046-temporary-chat-in-chatgpt) and choose Unpersonalized before sending the first message if that option is available. Otherwise, I turn Memory off if necessary, review custom instructions and connected apps separately, and record the settings I actually used.

Location can still affect results. I name the city or market in the prompt and record the date, language, account plan, model or mode shown, and the broad location I’m testing from. OpenAI explains [what can influence a search](https://help.openai.com/en/articles/20001763-chatgpt-search-recommendation-ranking-and-personalization).

**Check that a web search took place.** I look for search activity and citations in the response. If I can’t confirm a search, I keep that response separately and run the test again. The [Sources panel](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt) can include other relevant links alongside citations, so I check which links appear next to a claim. An icon alone can’t establish which personalisation settings applied.

**Run each core prompt three times.** I use identical wording in three separate chats. If I then ask “Which one is cheapest?”, I log that as a follow-up. If the business appeared twice, I report “appeared in two of three runs”. I use those three observations to flag patterns worth checking. A long-term recommendation rate would require more data.

**Trace each claim back to a source.** I open every cited page and find the passage that supports each material claim. I mark it as verified, outdated, conflicting or unverified. If the owner confirms a detail, I also note whether a customer could find it online.

For instance, an English-language page tells me there’s information available in English. I’d need further evidence before telling a customer they could receive the entire service in English.

### A copy-ready audit log

[**Open the audit log template (CSV)**](audit-log.csv) · One row per independent run. Download the raw file to use it in a spreadsheet.

| What I record | Fields |
| --- | --- |
| Test conditions | Track, date, market, language, location, plan, model and settings |
| Reproducibility | Exact prompt, run number, search activity and saved response |
| Visibility | Mention, explicit recommendation and location of the link to the business |
| Evidence | Source URLs, verified facts, conflicts, gaps and risks |

If the answer names the business without linking to its site, enter “Yes” under “Brand mentioned” and “None” under “Website citation”. Keep any third-party links in the sources column.

**Summarise each prompt separately.** A sample entry for a Track A prompt might read “Three runs, two mentions, one recommendation, no inline citations of the company’s website.” I then list the competitors and third-party sources that appeared most often. These counts are illustrative.

### Follow the links beyond the website

For local services and purchases where reputation matters, I start with the outside sources that actually surfaced in the answers.

- Do business listings and trade directories agree with the company’s website on its name, locations, services and opening hours?
- Which review platforms do customers use in this market and language? Do the reviews refer to the same branch and service?
- Do the terms mentioned in round-ups, trade publications, partner pages and community discussions such as Reddit still apply?

If the website already shows the correct opening hours but the answer cites an outdated business listing, I’d start by fixing the listing.

## 4. Check access, crawling and indexing

Three answers with no direct citations can have many explanations. Before rewriting a page, I make a few technical checks.

| No. | What I check | What I do next |
| --- | --- | --- |
| 1 | **Public access.** Can a visitor open the page without signing in? Are prices and conditions available as readable HTML text? | I compare the page with the content that loads after interaction. If key details appear only in an image or require a click to load, I suggest adding them as accessible text. |
| 2 | **Crawler access.** Which rules in the live `/robots.txt` apply to `OAI-SearchBot`? | If I suspect a block, I ask the platform or host to check the access logs, CDN and firewall rules. |
| 3 | **Indexing directives.** Does a robots meta tag or the `X-Robots-Tag` HTTP header specify `noindex`? | I confirm that the owner wants the page indexed before asking the site maintainer to correct an unintended restriction. |
| 4 | **Index status.** I inspect each priority URL in Google and Bing using the access or screenshots available. | I look into any exclusions before requesting a fresh crawl or indexing where appropriate. If I don’t have access or screenshots, I mark this check as outstanding. |

[OpenAI’s crawler documentation](https://developers.openai.com/api/docs/bots/) distinguishes `OAI-SearchBot`, used for search, from `GPTBot`, which crawls content that may be used for model training. Site owners can set permissions for the two independently.

I also check crawling and indexing separately. For example, [Google needs to crawl a page to see its noindex directive](https://developers.google.com/search/docs/crawling-indexing/block-indexing). [Google Search Console](https://support.google.com/webmasters/answer/9012289?hl=en) and [Bing Webmaster Tools](https://www.bing.com/webmasters/help/url-inspection-55a30305) each report on their own index. Inclusion in either index doesn’t guarantee a citation in ChatGPT.

If I suspect a block, I include the URL, the time of the problem and [OpenAI’s published search crawler IP ranges](https://openai.com/searchbot.json) in the support request.

**A request for the platform or hosting provider**

> Could you check the access logs for [URL] around [date, time and time zone]? Did requests from OpenAI’s published OAI-SearchBot IP ranges reach the page? What status codes did they receive? If the CDN or firewall blocked any requests, which rule was triggered, and how can we correct an unintended block while keeping other restrictions in place?

## 5. Decide what to add, change or keep

I prioritise gaps that could change a customer’s decision, then consider the effort involved. Each item gets a source, a suggested action and an owner. I also mark the parts of the website that already answer the question well.

Back to the bottles. Suppose the supplier confirms that this model allows mixed stock colours and that an order of 250 units in each colour qualifies. Here’s how I’d rewrite “Minimum order 500 units”.

> The minimum order is 500 units per model. You can combine two stock colours. For example, 250 units of each colour would meet the minimum.

I’ve deliberately left out “at least 250 per colour”. **A supplier who accepts a 250/250 split hasn’t necessarily told us whether they’ll accept 200/300.** I’d need to check that separately.

Here’s a sample of the action list I’d give the team. The test counts and technical issues are hypothetical.

[**Open the full action list (CSV)**](action-list.csv)

| Priority and page | Decision | Owner |
| --- | --- | --- |
| 1 · High · Product page | **Change** Confirm and state which models allow mixed colours and any minimum per colour. | Site owner |
| 2 · High · FAQ | **Add** Give the minimum for custom colours or explain how to request a quote. | Sales team |
| 3 · High · Site access | **Change** Check the rule against the published IP ranges, correct the block and verify the logs. | Platform or host support |
| 4 · Medium · Homepage | **Keep** Leave the introduction as it is. | No action |

If helpful, I’ll walk the team through the top three priorities and send a short written recap of the next steps we agree on.

I record when the changes go live. Once the updated information is available, I rerun the same prompts under comparable conditions. I check whether there’s now evidence for the answer that was wrong or missing, then compare mentions, recommendations and direct citations separately.

---

[Read the AEO case study](MOQ-Case-Study.md) · [Xiaomeng Liu](https://byxiaomengliu.com/about/)
