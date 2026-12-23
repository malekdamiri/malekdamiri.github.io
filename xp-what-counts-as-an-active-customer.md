Ask five teams how many active customers the business has and you will usually get five numbers. Sales counts accounts with an open contract. Finance counts accounts that paid an invoice this quarter. Product counts anyone who logged in during the last thirty days. Support counts anyone who opened a ticket. None of them is wrong. They are answering different questions with the same word.

The trouble starts when one of those numbers lands on an executive slide without its definition. Someone compares it with last quarter’s number, which came from a different team, and a perfectly ordinary quarter suddenly looks like a collapse or a breakout. I have seen more time lost to arguing about “active” than to almost any other metric, mostly because nobody wrote down what it meant before they started counting.

## Decide what activity means for this business

An active customer is a customer who did the thing that makes the business money, recently enough that you expect them to do it again. That sentence has two parts, and both need a decision.

The first part is the qualifying action. For a subscription product it might be a paid, unexpired contract. For a marketplace or a trading business it is usually a transaction, not a login, because a login that never turns into a transaction is interest, not revenue. Pick the action that sits closest to revenue and say so in writing. If you also want to track logins, give them a different name, such as engaged users, so the two never get mixed.

The second part is the window. Thirty days, ninety days, and twelve months all have a place, and the right one depends on how often a healthy customer naturally acts. A customer who buys once a quarter will look inactive under a thirty-day rule most of the time. Look at the gaps between transactions for customers you know are healthy, and choose a window that covers most of those gaps. Then write the window into the metric’s name: “90-day active customers” is harder to misuse than “active customers.”

## Handle the edge cases on purpose

Every definition has edges, and the edges are where the numbers drift. Settle these before you publish anything:

- **Test and internal accounts.** Exclude them by a flag, not by a list of names someone keeps in their head.
- **Refunds and reversals.** Decide whether a transaction that was fully reversed still counts as activity. Usually it should not.
- **Parent and child accounts.** Decide whether you are counting legal entities, billing accounts, or users. Mixing levels is the fastest way to double count.
- **Minimum size.** If a one-dollar transaction makes a customer active, say so. If it should not, set a floor and say what it is.
- **Reactivations.** A customer who goes quiet for six months and comes back is not a new customer. Track them as reactivated so growth figures stay honest.

## Write it so a query can follow it

A definition is finished when two analysts can write the query separately and get the same number. That usually means the definition names the table, the date field, the filters, and the window. Something like this is enough to remove most of the ambiguity:

``` sql
-- 90-day active customers as of a given date
select count(distinct t.customer_id) as active_customers_90d
from transactions t
join customers c on c.customer_id = t.customer_id
where t.status = 'settled'
  and t.net_amount > 0
  and c.is_internal = false
  and t.settled_at >= dateadd(day, -90, :as_of_date)
  and t.settled_at <  :as_of_date;
```

The query is not the point. The point is that every choice in it, settled rather than created, net rather than gross, the internal flag, the window, is visible and can be challenged. Put the query next to the definition in your metric dictionary so nobody has to reverse engineer it from a dashboard.

## Report the movement, not just the total

A single active customer count hides most of what matters. The same total can come from a stable base or from heavy churn masked by heavy acquisition. Once the definition is agreed, report the bridge from one period to the next: customers at the start, plus new, plus reactivated, minus those who went inactive, equals customers at the end. That bridge is where the real conversation happens, because it tells you whether the business is keeping the customers it already has.

Defining an active customer is unglamorous work. It is also the foundation for retention, revenue per customer, and nearly every growth metric built on top. Get the word pinned down first, and the arguments that follow can be about the business instead of about the spreadsheet.

*Opinions are my own, not my employer’s.*

*Originally published at [malekdamiri.com](https://malekdamiri.com/writing/what-counts-as-an-active-customer/).*
