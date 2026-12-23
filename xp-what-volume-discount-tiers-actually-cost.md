Volume discounts are one of the most common pricing tools in transaction businesses, and one of the least measured. A customer trades or buys more, they move into a cheaper tier, and everyone treats it as good news. Sometimes it is. Sometimes the business is paying customers a discount for volume they would have brought anyway, and the revenue line quietly gets thinner while the volume line looks great.

The question worth asking is simple: what does each tier cost, and what does it buy? Answering it takes a little more care than reading a pricing page.

## Start with the effective rate

The headline fee schedule tells you what a customer would pay at each tier. It does not tell you what customers actually pay, because the mix of customers across tiers moves every month. The number to track is the effective rate: total fee revenue divided by total volume, for the whole business and for each segment.

When the effective rate falls, there are only a few possible reasons. Prices were cut. Customers moved into cheaper tiers. The mix shifted toward segments that already paid less. Or negotiated deals overrode the schedule. Each of these calls for a different response, so the first job is to separate them. This is the same volume, mix, and rate split I use for any revenue change, applied to tiers instead of products.

## Measure the cost of each tier

For every customer in a discounted tier, you can calculate what they would have paid at the base rate and compare it with what they did pay. The difference is the revenue the tier gave away.

``` sql
select tier,
       count(distinct customer_id)                      as customers,
       sum(volume_usd)                                  as volume_usd,
       sum(fee_usd)                                     as fee_usd,
       sum(fee_usd) / nullif(sum(volume_usd), 0)        as effective_rate,
       sum(volume_usd * base_rate) - sum(fee_usd)       as discount_given_usd
from monthly_customer_fees
where fee_month = '2026-11-01'
group by tier
order by tier;
```

This number is not a loss in itself. It is the price of whatever behavior the tier was meant to encourage. But writing it down turns a vague belief that discounts drive volume into a cost that has to be justified.

## Ask what the discount bought

The real test is whether customers changed their behavior because of the tier. A few ways to look at it, roughly from easiest to most convincing:

- **Bunching at thresholds.** If many customers sit just above a tier boundary, the tier is influencing behavior. If they are spread evenly, it may not be.
- **Before and after crossing.** Compare a customer’s volume in the months before they reached a tier with the months after. Growth that continues at the same pace was probably coming anyway.
- **Customers who did not qualify.** Compare customers who just reached a tier with similar customers who just missed it. If both groups grow at the same rate, the discount is not what drove the growth.
- **Retention.** Some tiers exist to keep large customers from leaving. In that case, the right comparison is churn among large customers, not volume.

None of these is a perfect experiment, and markets add noise of their own: when overall activity rises, every customer’s volume rises with it, and tiers look more effective than they are. Comparing customers against the market as a whole, rather than against their own history alone, removes much of that.

## Watch for tier drift

Tier boundaries are usually set once and rarely revisited. Over time, as average customer size grows, more and more customers end up in the cheaper tiers without any change in pricing policy. The effective rate drifts down a little every quarter, and because no single decision caused it, nobody owns it. A simple quarterly chart of volume share by tier makes this drift visible before it becomes a pricing conversation held in a hurry.

## Make tiers a reviewed decision

The practical outcome is a short recurring review: the effective rate and its drivers, the discount given by tier, and any evidence about what that discount bought. It does not need to be complicated. It needs to happen, so that pricing tiers are treated like any other investment, with a cost that is measured and a return that is checked, instead of a fixed part of the furniture.

*Opinions are my own, not my employer’s.*

*Originally published at [malekdamiri.com](https://malekdamiri.com/writing/what-volume-discount-tiers-actually-cost/).*
