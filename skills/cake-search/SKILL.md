---
name: cake-search
description: How to search and recommend products from CAKE, a members-only shopping community, with the CAKE MCP tools. Use whenever a CAKE member asks to find, shop for, or get ideas for clothing, shoes, bags, jewelry, beauty, home or gifts ("find me a dress for a winter wedding", "gifts for mom under $200", "what's new from Khaite", "build me a Malibu dinner look"), or asks where their CAKE Cards go furthest. For how CAKE Cards, the wallet and member pricing work, use the cake-membership skill.
license: MIT
---

# Searching CAKE

CAKE is a private membership. Members hold **CAKE Cards**, which are
brand-specific credits or discounts (for example "$150 CAKE Card" or "25% off"), and they shop
partner brands at a **member price**. The `cake` MCP server searches the
catalog *as the signed-in member*. Every price and offer it returns is
already resolved for that member. Never compute or guess a discount yourself.

## The tools

| Tool | Use it for |
|---|---|
| `show_product_recommendations` | **Default for anything the member will look at.** Same filters as `search_products`, plus `title` and `note`. Hosts that support MCP Apps show the results as CAKE's product grid. Tapping a product opens its full product page with gallery, sizes, savings breakdown and a Shop link. |
| `search_products` | Raw product data for your own reasoning: comparing, shortlisting before you show, or checking whether something exists. |
| `search_brands` | Turn a brand name into a **brand slug**. `multiBrandOnly: true` lists retailers such as Olivela, Bessette and Kirna Zabete, where one CAKE Card covers a whole multi-designer cart. |
| `get_my_wallet` | The member's CAKE Cards and perks: which brands they already hold credit at. |
| `get_shop_nav` | The full shop menu. **It is about 120 KB. Don't call it routinely.** Use [references/catalog-map.md](references/catalog-map.md) for category values and collection slugs, and call it only when you need something that file doesn't have. |

If `show_product_recommendations` isn't available (older server), use
`search_products` and present a short list with name, brand, price and offer,
linking each `pdpUrl`.

## Turning a request into a search

Use structured filters for anything that has one, and put only the *description*
in `searchText`. Search is semantic: it ranks by meaning across product
images and text.

1. **Budget → `maxPrice`** (dollars, the brand's retail price). "Under $200" is
   `maxPrice: 200`, not text. Use `priceRanges` (`under-250`, `250-500`,
   `500-1000`, `1000-plus`) only for a band.
2. **Brand → `search_brands`, then `brandSlugs`.** Don't put a brand name in
   `searchText`. Some brands, Theory among them, don't carry their name in the
   searchable text and return nothing that way, but filter perfectly by slug.
3. **Product type → `categories`**, with the exact value from the catalog map
   (title case, for example `["Dresses"]` or `["Boots"]`). **Don't pass a category
   name as `collectionSlug`**: menu slugs like `dresses` are not collections and
   error.
4. **Colour → `colors`**, **title case** (`["Red"]`, `["Black"]`). Lowercase
   values silently return zero results. Unusual shades ("maroon", "cobalt",
   "sage") work better in `searchText`.
5. **Curated edits → `collectionSlug`** only for real collections: `just-in`,
   `last-7-days`, `last-30-days`, `bridal-shop`, seasonal edits. See the catalog map.
6. **Everything else → `searchText`**, short and descriptive:
   "silk slip dress", "chunky gold hoops", "cozy cashmere for travel".
   Occasion and vibe phrasing works well ("winter wedding guest", "Malibu
   dinner"). Very short or very generic one-word queries are the weakest.
   Add a noun ("maroon dress", not "maroon").
7. **Sort** only when asked: `price_asc`, `price_desc`, `savings_desc` ("best
   deals"), `popularity_desc`. `searchText` ranks by relevance and overrides sort.

Example: "a black Theory dress under $300 for a work dinner" becomes
`search_brands({query:"theory"})` and then
`show_product_recommendations({searchText:"dress for a work dinner",
brandSlugs:["theory"], colors:["Black"], maxPrice:300, title:"Theory for
dinner, under $300"})`.

## Reading results

- `search.noCloseMatches: true` means nothing closely matches and these are only the
  nearest pieces. **Say so plainly**, then broaden the search: drop a filter, or use
  a near synonym.
- `search.corrections` and `search.priceLimit` show how the query was read
  (typos fixed, a typed price read as a limit). Mention a correction if it
  changes the meaning.
- `offerLabel` is the member's offer at that brand, for example
  `{displayValue:"$150", kind:"cake-card"}`, which reads "$150 CAKE Card". Quote it
  as given.
- Zero results with filters: remove the most specific filter first, usually
  colour or size, before giving up.
- Paginate with `cursor: nextCursor`. The grid's own "Show more" button already does this, so
  don't page for it.

## Recommending well

- **One good grid beats several.** Run your exploratory searches with
  `search_products` if needed. Then call `show_product_recommendations` once
  with a clear `title` ("Gifts for Mom under $200") and a one-line `note` saying
  why these picks.
- **After the grid, don't re-list the products.** The member can see them.
  Add one or two sentences: a standout pick, a styling idea, or a CAKE Card
  angle.
- **Use the wallet.** When the member has CAKE Cards, call `get_my_wallet` and
  favour those brands (filter with their slugs), or point out "you have a $150
  CAKE Card at Casalina".
- **Outfits and multi-item gifts:** a multi-brand retailer lets one CAKE Card
  cover several pieces. Find them with `search_brands({multiBrandOnly:true})`.
- **Gifts:** ask for, or infer, the recipient and budget. Gift boxes, cashmere,
  candles, fine jewelry and beauty sets do well.
- Talk like CAKE: warm, confident and brief. Call shoppers "members". Say "CAKE
  Card", never "coupon". Never invent stock, sizes or prices.

How CAKE Cards, minimum spend, Insider Status and the wallet work, and where to
send a member with a problem: the `cake-membership` skill.

More: [references/catalog-map.md](references/catalog-map.md) has category values
and collection slugs. [references/examples.md](references/examples.md) has worked
requests.
