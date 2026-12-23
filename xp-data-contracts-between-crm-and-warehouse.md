Most revenue reporting problems I have been asked to fix were not reporting problems. The dashboard was fine. The SQL was fine. Somewhere upstream, someone renamed a CRM field, added a picklist value, or changed a validation rule, and nobody downstream knew until an executive asked why a number looked strange. The fix was always fast. Finding it was not.

A data contract is a simple idea that prevents most of this: a written agreement between the people who own a source system and the people who depend on its data. It says which fields downstream reporting relies on, what values they can hold, and what has to happen before any of that changes. It is less a technical artifact than a habit of telling each other things.

## Why the CRM is the usual culprit

CRMs are designed to be changed by administrators, often quickly and without code. That is a feature. Sales leadership wants a new stage or a new field before next week’s pipeline review, and a good admin can deliver it in an afternoon. The cost is that the CRM changes far more often than the warehouse models built on top of it, and the people making those changes rarely see the queries that will break.

Common examples are almost boring: a stage renamed from “Negotiation” to “Contracting,” a new opportunity type that a revenue model silently drops because it filters on a fixed list, a currency field that starts storing local amounts instead of converted ones, or a required field that becomes optional and starts arriving empty.

## What goes in the contract

Keep it short enough that someone will actually read it. For each source object that reporting depends on, I write down:

- **The fields that matter.** Not every field, just the ones a revenue model, dashboard, or commission calculation reads.
- **Allowed values.** For picklists, the full list, and what each value means. For amounts, the currency and whether tax or discounts are included.
- **Required or optional.** And what a blank value should be taken to mean.
- **Owners on both sides.** One person who approves changes in the source system and one who owns the downstream models.
- **The change process.** How much notice is needed for a rename, a new value, or a retired field, and where that notice is posted.

That is the whole document. A single page per object is usually enough, kept in the same place as the metric dictionary so definitions and sources live together.

## Back the agreement with tests

A written contract will be forgotten the week someone is in a hurry, so back it with automated checks that run every time the data loads. The checks do not need to be clever. They need to fail loudly when the source no longer matches what the contract says:

``` sql
-- Fail if the CRM sends a stage the models don't know about
select stage_name, count(*) as rows_affected
from raw_crm.opportunities
where stage_name not in (select stage_name from ref.opportunity_stages)
group by stage_name;

-- Fail if a required field starts arriving empty
select count(*) as missing_close_dates
from raw_crm.opportunities
where is_closed = true
  and close_date is null;
```

If either query returns rows, the load should stop or at least alert the owners named in the contract. The goal is to learn about a change from a test at 6 a.m. rather than from a confused message in a leadership channel at 4 p.m.

## Make the easy path the safe path

The contract only works if following it is easier than going around it. A few things help. Give CRM admins a short checklist for changes that touch contracted fields, and put it where they already work. Agree that adding a new picklist value is cheap and needs only a heads-up, while renaming or removing one needs a few days’ notice. And when the data team gets a heads-up, respond quickly, so the admin who gave it sees the benefit and does it again.

None of this requires a new tool. It requires two teams agreeing that the CRM is not only a sales system but also the first step of the company’s revenue reporting, and treating changes to it with the care that implies. Once that agreement is written down, the strange number on the executive slide becomes a lot rarer.

*Opinions are my own, not my employer’s.*

*Originally published at [malekdamiri.com](https://malekdamiri.com/writing/data-contracts-between-crm-and-warehouse/).*
