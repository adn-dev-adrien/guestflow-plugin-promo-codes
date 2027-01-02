# Specs — index

The specs of what this repository does: the spec answers *why*, the code answers *what*. Paths and method are those of
GuestFlow ([specs/README.md](https://github.com/adn-dev-adrien/guestFlow/blob/master/specs/README.md)); a spec cited but absent here is one of GuestFlow.
Paths `server/src/plugins/…` and `client/src/plugins/…` are where GuestFlow lays this repository.

## site

- `promo-codes` — time-boxed promo codes (percent or amount, Paris date+time window, optional cap, one per transaction) made in GuestFlow and typed on the site for stays (fills the stay discount line), content gift vouchers (full voucher, lower price) and outside bath sessions; plugin `promo-codes`, generic seam `ctx.promoTarget` / `ctx.promoCodes` (SDK 2.78.0). Code: `server/src/plugins/promo-codes/`, `server/src/domains/pricing/utils/promoCodes.js`.
