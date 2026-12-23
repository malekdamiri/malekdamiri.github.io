The first SQL I wrote at work was correct and almost impossible to read. It produced the right numbers, and six months later I could not explain how. Nobody else could either, which meant every change request came back to me. Most analysts in operations roles go through this, especially those of us who taught ourselves. The query works, so it ships, and the cost shows up later.

Maintainable SQL is not about style for its own sake. A query that someone else can read, check, and change safely is a query the business can keep relying on after you move on to the next problem. These are the habits that made the biggest difference for me.

## Build it in named steps

Long queries become readable when each step has a name. Common table expressions let you break the logic into stages that read top to bottom, each doing one thing: pick the rows, clean them, join them, aggregate them.

``` sql
with closed_deals as (
  select opportunity_id, account_id, close_date, amount_usd
  from crm.opportunities
  where is_won = true
    and close_date >= '2026-01-01'
),

deals_with_segment as (
  select d.*, a.segment
  from closed_deals d
  join crm.accounts a on a.account_id = d.account_id
)

select segment,
       date_trunc('month', close_date) as close_month,
       count(*)        as deals,
       sum(amount_usd) as bookings_usd
from deals_with_segment
group by 1, 2
order by 1, 2;
```

Someone new to this query can check each step on its own by selecting from it. That is the real benefit: you can test the middle of the logic, not just the final answer.

## Say why, not what

Comments that repeat the code are noise. Comments that explain a business rule are the most valuable lines in the file. “Exclude internal accounts” tells me nothing the filter does not. “Exclude partner-sourced renewals because finance books them in a separate ledger” tells me why the filter exists and who to ask before removing it. Every hard-coded date, magic number, or unusual exclusion deserves one sentence of why.

## Be explicit about grain

The most common bug I see in revenue SQL is a join that quietly changes the grain of the data. You join opportunities to products, and suddenly one deal appears three times and bookings are triple counted. The fix is to state the grain of each step, in a comment or in the name, and to check it. A quick test that the count of rows equals the count of distinct keys catches most of these before they reach a dashboard.

``` sql
-- Grain check: one row per opportunity
select count(*) as row_count, count(distinct opportunity_id) as key_count
from deals_with_segment;
```

## Name things for the reader

Column names are documentation. `amount_usd` is better than `amt`, and `bookings_usd` is better than `sum_1`. Include units and currencies in names when they matter. Use the same name for the same concept everywhere, so that `close_date` in one model means exactly what it means in the next. Aliases like `a`, `b`, and `c` save a few keystrokes and cost every future reader a minute of decoding.

## Keep logic in one place

If the definition of a won deal is written into ten dashboards, it will eventually be written ten slightly different ways. Put shared logic in one model or view and have everything else read from it. When the definition changes, you change it once, and every report moves together. This is also where a metric dictionary earns its keep: the definition in the document should point to the model that implements it.

## Leave it better than you found it

You will not rewrite every old query, and you should not try. But each time you touch one, leave it a little clearer: rename a cryptic column, split one tangled step into two, add the comment you wished had been there. Over a year, that adds up to a codebase other people can work in, which is the only kind that survives a reorganization.

Correct SQL answers today’s question. Maintainable SQL keeps answering it after you are no longer the one being asked.

*Opinions are my own, not my employer’s.*

*Originally published at [malekdamiri.com](https://malekdamiri.com/writing/writing-sql-someone-else-can-maintain/).*
