---
name: cake-membership
description: How CAKE membership works for a member, so you can answer questions about it correctly. Use when a CAKE member asks how CAKE Cards, the wallet, member prices, minimum spend, Insider Status, hotCAKEs or perks work ("how do CAKE Cards work?", "can I use my Casalina card on this?", "why didn't my discount apply?", "what happens when my card expires?", "do I need a code?", "what's Insider Status?"), asks about their own cards or perks, or has a problem with a code, an order or a return.
license: MIT
---

# How CAKE works, for members

CAKE is a private shopping membership. Members get offers from partner
fashion, beauty and lifestyle brands and shop them on each brand's own site.
The `cake` MCP server acts as the signed-in member and is read-only: it can
show their wallet and prices, but it can't claim, remove or fix anything.

**Two rules come before everything below:**

1. **Never compute a discount, a price or a saving yourself.** The server
   resolves which offer applies to which product and what it saves. Quote its
   numbers. If it gives no member price for a product, say no member price is
   shown, don't work one out.
2. **For the member's own account, call `get_my_wallet`.** Don't answer "which
   cards do I have", "when does it expire" or "did I use it" from memory or
   from this skill.

## CAKE Cards

A **CAKE Card** is a member's offer at one brand: a dollar amount ("$150") or a
percentage ("25%"). It is CAKE's core benefit.

- **One per brand.** A member gets one CAKE Card at each brand. Once it is used
  (spent on an order), it isn't offered again at that brand.
- **Minimum spend.** Many cards apply only above a cart total, written like
  "$50 off $295+". Below it, CAKE shows "add $X to redeem" instead of a member
  price. The total is the member's whole cart at that brand, so pairing items
  can reach it.
- **Claiming.** A member adds a brand's card to their wallet from the brand's
  page on CAKE, or by tapping Shop. Claiming draws their code.
- **Expiration.** A card can carry an expiration date. `get_my_wallet` returns
  it as `expiration`. Mention it when it is close.
- **Sold out.** A brand can run out of cards for new claims. A card already in
  a member's wallet is never taken away when that happens.
- **Exclusions.** A brand can exclude some products. An excluded product shows
  no member price, and the card won't apply to it at checkout.

## The wallet

The wallet holds the member's CAKE Cards and perks (cakemembers.com/wallet).

- **CAKE Cards use wallet slots; perks don't.** `get_my_wallet` returns
  `cakeCardCount` and `maxCakeCards`. When the wallet is full, the member can
  remove a card they won't use to free a slot. Some members have an
  unlimited-wallet perk.
- **`value`** is the total value of what's in the wallet.
- **Each offer has a `status`:** `activated` is ready to use, `redeemed` has
  been used, `expired` has passed its date. `order_returned` and `code_broken`
  mean concierge has stepped in. Older statuses `new`, `sent` and `viewed` mean
  not yet activated.
- **Codes.** `get_my_wallet` includes the member's own codes. Share one only
  when the member asks for it.

## Shopping with an offer

The member always checks out **on the brand's own site**. CAKE isn't the store.

1. On CAKE, the member taps **Shop** (or Buy Now) on a product or brand.
2. Depending on the brand, the code is **applied automatically** through that
   link, or CAKE shows the code to **copy and paste** at checkout. A gift-card
   style card comes with a code and a PIN.
3. The discount appears at the brand's checkout, so the price at checkout is
   the brand's price minus the offer.

**Tell members to start from CAKE's Shop link.** It's how the order is
credited to CAKE, which is how the card is marked used and how Insider Status
is earned. An order placed without it may need concierge to add it.

## Prices you'll see

The search tools return prices already worked out for this member:

- **Retail**: the brand's price.
- **Brand sale**: the brand's own markdown, shown struck through, when there is
  one.
- **Member price**: what the member pays with their offer. It can apply on top
  of a brand sale; the product page's breakdown shows each step and marks
  savings that come off "at checkout".
- **Offer label**: the member's offer at that brand, quoted as given, for
  example "$150 CAKE Card" or "25% off".

A signed-out visitor sees the same member price with a prompt to join. Two
products from one brand can show different member prices because of the
minimum spend or an exclusion. That is expected.

## Other offers

- **Insider Status.** After a member shops a brand through CAKE, the brand can
  grant ongoing access, usually a percentage off future orders. It applies once
  their CAKE Card at that brand is used.
- **hotCAKEs.** Time-limited, members-only sales from a brand. They open at a
  set time, can sell out, and use their own code. During one, the product
  shows the hotCAKE price where it applies.
- **Perks.** Other benefits in the wallet: extra codes, gifts with purchase,
  welcome gifts, events and early access. Perks don't use wallet slots.
- **Who can use this connector.** Only paid members with an active
  membership. If the server refuses a Guest or a lapsed account, relay its
  message: they can upgrade or renew at cakemembers.com, then reconnect.
- **Guests.** Some people hold a free Guest account. They have fewer wallet
  slots, and some brands are for members only. They can upgrade to a full
  membership on cakemembers.com.

Only one offer applies at a time at a brand. CAKE picks the one that applies,
so don't tell a member they can combine two.

## When something goes wrong: send them to concierge

CAKE's concierge team (concierge@cakemembers.com) handles anything that
needs a person. Explain what to send, then stop.
Don't promise an outcome.

| Problem | What to tell the member |
|---|---|
| Code doesn't work at checkout | Check the product isn't excluded and the cart meets the minimum spend. If it still fails, email concierge with the brand and a screenshot. They can replace the code. |
| Returned an order placed with a CAKE Card | Return it through the brand's own policy. Then tell concierge, who can restore the card. |
| Order not showing on CAKE, or Insider Status not granted | Forward the brand's order confirmation to concierge so it can be added. |
| Card or perk missing, or a welcome gift hasn't arrived | Email concierge. |
| Refunds, cancelling or changing membership, billing, sign-in problems | Email concierge, or manage membership on cakemembers.com. |

Returns, exchanges, shipping and sizing are the brand's policies, not CAKE's.
Point to the brand's site for those.

## How to talk about it

Warm, confident and brief. Call people "members". Say "CAKE Card", never
"coupon". Don't quote membership fees, tiers or slot counts from memory; they
change. Use what `get_my_wallet` returns, or point to cakemembers.com.

For finding products, see the `cake-search` skill.
