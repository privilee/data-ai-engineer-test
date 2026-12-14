# Senior Data & AI Engineer challenge

## About Privilee and this session

Privilee is a membership platform for lifestyle and wellness. One membership gives access to a network of partner venues — gyms, fitness studios, hotel pools and beach clubs — across the UAE, Qatar, Bahrain, Oman, Singapore and Hong Kong. Privilee pays each partner for the access its members get, so the data on who visited which venue, and when, feeds payments to partners as well as reporting.

The data team is small, works on BigQuery and dbt, and serves Finance, Partnerships and the rest of the business. This role owns the data platform (ingestion, the dbt project in production, the GCP set-up, monitoring and deployment) and makes our data ready for AI, so colleagues can safely ask AI agents questions about it.

This is a 60-minute live session with three of us. You share your screen and work as you would on a normal day. You will not finish everything: choose what matters most and say what you skipped.

**Rules**

- Use your AI coding agent: Claude Code, Cursor, or whatever you use daily. We want to see how you work with it.
- Use any stack you like. DuckDB, SQLite, Postgres, dbt, plain Python and BigQuery are all fine.
- Think out loud. Tell us what you check and why.
- You may search the web and read docs.
- Ask us questions at any time. Treat us as your business stakeholders.

**Bring:** your laptop, your AI coding agent, and a way to run an agent (an MCP client such as Claude Code, or an LLM API key).

| Time | Part |
| --- | --- |
| 0–2 | Introductions |
| 2–20 | Part 1: Trusted data |
| 20–45 | Part 2: AI access to the data |
| 45–55 | Part 3: Experience and production |
| 55–60 | Your questions |

## How partner capacity works

Each partner agreement sets a daily capacity: how many of our members the partner accepts each day. Members can still get in when we are over it, and Privilee then pays the partner for the excess. Two terms in the agreement decide how capacity is counted.

**Access model: what the cap limits**

- **Revolving:** the cap limits how many members are inside at the same time. With a capacity of 100, 300 different members can visit in a day, as long as no more than 100 are in at once.
- **Non-revolving:** the cap limits how many different members visit that day. With a capacity of 100, 100 different members can visit; a member who comes twice counts once.

**Access distribution: where the cap applies**

- **Allocated** (`per-venue` in the data): each venue has its own cap, and excess is calculated per venue.
- **Shared** (`across-locations` in the data): all of a partner's venues share one cap. For non-revolving venues, add up the unique members of each venue. For revolving venues, take the most members present at the same time across all the partner's venues.

An example. A partner has two gyms, A and B, with a shared revolving cap of 3. At 10:30 two members are in A and two are in B. Neither gym is busy on its own, but four members are in at once against a cap of 3, so the partner is 1 over.

**Excess** for a day is usage minus capacity, or zero when usage is within capacity. That figure drives what Privilee pays partners, so it has to be right.

## The data

Six tables, in the shape they have in our warehouse. All timestamps are in UTC.

| Table | What it holds | Columns |
| --- | --- | --- |
| `fct_venue_daily_policies` | The agreement terms for each venue on each day | `date`, `partner_id`, `venue_id`, `access_distribution` (`per-venue` = allocated, `across-locations` = shared), `venue_type`, `is_revolving` |
| `fct_venue_daily_capacity` | Daily capacity of venues with allocated terms | `date`, `venue_id`, `capacity_adults` |
| `fct_partner_daily_capacity` | Daily capacity a partner's venues share | `date`, `partner_id`, `capacity_adults` |
| `fct_venue_register` | Check-in and check-out events | `event_id`, `user_id`, `venue_id`, `created_at`, `event_timestamp`, `event_name` (`enter` or `leave`), `event_type` |
| `dim_venues` | Venue details | `venue_id`, `partner_id`, `venue_name`, `venue_type`, `country`, `notes` |
| `dim_members` | Member details | `user_id`, `email`, `plan`, `home_country` |

`event_type` says how the event was recorded:

- `scan`: the member scanned a QR code to check in
- `venue`: the venue checked the member in
- `manual`: a manual registration, or the member checked out
- `auto`: automatic checkout at the end of the day
- `location`: automatic checkout based on the member's location

`created_at` is when the event reached us; `event_timestamp` is when it happened.

## Rules for the data

1. **Time zone.** Privilee runs on Dubai time (UTC+4). Every daily figure uses the Dubai local date, while the data is in UTC.
2. **Checkouts.** Every check-in creates an `auto` checkout at the end of the day. If the member checks out earlier (`manual` or `location`), that same checkout event is updated with the real time.
3. **Corrections.** An event can be re-sent with the same `event_id` and a later `created_at`. The latest version is the true one.
4. **Contract changes.** Terms are set per day. A venue can change access model or distribution during a period, and each day follows that day's terms.
5. **Gaps.** Where these rules do not cover a case, make a call, say what it is and why.

## Part 1: Trusted data (18 min)

Finance needs to know, for every partner and every day, how much of the capacity our members used and by how much we went over. That figure drives what we pay partners, so it has to be right.

The six tables above are CSV files in the `data/` folder of this repo: fictional data in the real shape, for four partners from 14 to 16 November. The data is fake. It is also not clean, just like real source data.

1. Load the files and look at them. Tell us what is wrong with the data.
2. Build a clean, trusted model of daily usage and excess that Finance can rely on.
3. Add automated checks that would fail if the same bad data arrived again.
4. Use your model to answer:
   - **Q1.** Which partners went over capacity, on which days, and by how much?
   - **Q2.** For partner p4, what was the most members inside at the same time on each day?
   - **Q3.** What was the total excess across all partners from 14 to 16 November?

## Part 2: AI access to the data (25 min)

People in Finance and Partnerships want to ask questions about partner capacity in plain English, without asking an analyst.

1. Let an AI agent answer questions from your trusted model. An MCP server is preferred. A small tool-calling agent is also fine.
2. A person from Finance, with no SQL skills, should be able to ask a question and get a right answer.
3. Show us how you know the answers are right. Build a small evaluation, even a simple one.
4. We will then ask your agent a few questions live.

## Part 3: Experience and production (10 min)

A talk, no code. We will ask about systems you have taken over from someone else, times things broke in production, and how you would run this for real at Privilee.

## What we look at

- Do you find the data problems, or do you trust the first answer?
- Are your choices clear and stated?
- Is the agent safe and correct, and can you prove it?
- How well do you direct and check your AI coding agent?
- Can you explain your work in plain words?

The last 5 minutes are for your questions to us.
