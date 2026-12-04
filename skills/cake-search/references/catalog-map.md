# CAKE catalog map

This is a snapshot of `get_shop_nav`, taken December 2026. Use it instead of calling that
tool. Call `get_shop_nav` only when you need a value this file doesn't list
(new seasonal edits change often).

## `categories` values

Pass these **exactly as written**: title case, with `&` where shown. For example
`categories: ["Ballet Flats", "Loafers"]`.

| Department | Categories |
|---|---|
| Clothing | Activewear · Blazers & Suits · Bottoms · Denim · Dresses · Intimates · Jumpsuits & Rompers · Knitwear · Loungewear · Outerwear · Skirts · Swimwear & Beachwear · Tops |
| Shoes | Ballet Flats · Boots · Heels · Loafers · Pumps · Sandals · Sneakers |
| Bags | Backpacks · Handbags · Travel & Luggage |
| Accessories | Belts · Gloves · Hair · Hats · Scarves · Sunglasses · Wallets |
| Jewelry | Bracelets · Earrings · Necklaces · Rings · Watches |
| Beauty | Fragrances · Haircare · Makeup · Skincare · Tools & Accessories |
| Home | Bath · Bedding · Candles & Fragrance · Decor · Games · Jewelry Boxes & Trays · Kitchen & Dining · Wellness & Fitness |
| Kids | Accessories · Baby Clothing · Kids Clothing |
| Men's | Clothing |

The tools have no department filter ("all shoes"). Pass every category in that
department, or describe the department in `searchText` ("shoes").

The menu's own slugs (`dresses`, `boots`, `clothing-product-type`, …) are
**not** collections. Never pass them as `collectionSlug`.

## `collectionSlug` values (curated collections)

| Collection | Slug |
|---|---|
| New today | `just-in` |
| Last 7 days | `last-7-days` |
| Last 30 days | `last-30-days` |
| Last 30 days by department | `last-30-days-accessories`, `last-30-days-bags`, `last-30-days-beauty`, `last-30-days-clothing`, `last-30-days-home`, `last-30-days-jewelry`, `last-30-days-shoes` |
| The Bridal Shop | `bridal-shop` |
| Fall Sets | `fw-sets` |
| The Suede Shop | `suede-fall-26` |
| Emerging Designer Edit | `emerging-designers-26-ep` |
| Moda Operandi Edit | `moda-ep` |
| For Staying In | `cozy-szn-26-ep` |
| Just launched brands | `halfdays-winter-2026`, `weezie-ep`, `simonmiller-ep`, `alixofbohemia-ep`, `cynthia-rowley-ep`, `jenny-bird-ep`, `apparis-ep` |

Seasonal edits rotate. If a slug returns an error or nothing, fall back to
`searchText` plus filters.

## `colors` values

Title case: `Black`, `White`, `Red`, `Blue`, `Green`, `Pink`, `Brown`, `Beige`,
`Grey`, `Gold`, `Silver` and so on. Lowercase returns zero results. For
specific shades (maroon, cobalt, sage, butter yellow), put the shade in
`searchText` with a noun.

## Brands

There are about 450 partner brands. Always resolve names with `search_brands`; don't
guess slugs (`Tanya Taylor` is `tanya-taylor`, `Zadig&Voltaire` is
`zadigandvoltaire`). Multi-brand retailers, where one CAKE Card covers many
designers, include Olivela, Bessette, Kirna Zabete, Casalina and Maisonette.
Find more with `search_brands({multiBrandOnly: true})`.
