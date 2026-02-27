Personalized Search Highlighter

A browser extension that reorders and annotates search engine results (Google and Brave) based on user intent, trust, and historical preference — without fighting the search engine’s DOM updates.

What this extension does

Modern search engines frequently reshuffle results after the page loads. This extension adds a stable, user-controlled ranking layer on top of those results.

It does not replace the search engine’s ranking logic.
Instead, it visually reorganizes results according to what you care about.

Core features
1. Deliberate search prioritization

If you explicitly search for a site or domain (for example kalshi or kalshi.com):

That domain is always shown at the top of the organic results.

This priority overrides stars, scores, and general popularity.

2. Per-domain trust system

Each domain accumulates a persistent trust score:

Passive clicks increment trust

Manual upvote/downvote controls adjust trust

Trust scores are stored locally per domain

Results are highlighted based on trust tiers (high, medium, low, negative).

3. Starred domains

You can star a domain to always prioritize it below deliberate searches but above unstarred results.

Stars act as a manual preference override.

4. Blacklisting

Domains can be blocked entirely:

Blacklisted domains are hidden from results

If you deliberately search for a blacklisted domain, it is still shown

Blacklists are reversible from the result itself

5. Duplicate handling

Only the first occurrence of a domain receives controls and highlighting.
Duplicate results from the same domain are de-emphasized.
