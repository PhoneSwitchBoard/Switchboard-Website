---
title: "Time Groups"
---

A Time Group is a set of times and dates, such as your opening hours or the days the office is closed. On its own a Time Group does nothing: a **Time Condition** uses it to send calls one way when the time matches and another way when it doesn't. An inbound route or a phone menu option then sends calls to that Time Condition.

Only administrators can manage Time Groups.

## Create a Time Group

1. Go to `Settings` -> `Phone System` -> `Time Groups` and click **New Time Group**.
2. Enter a **Name**, such as `Office Holidays`. Letters, numbers, spaces, underscores and hyphens are allowed.
3. Optionally add a **Description**, then click **Create**.

The Time Group opens on its own page. Add its times and dates under **Add Entry** at the bottom.

![A Time Group with holidays set as relative days and fixed dates](/images/docs/time_groups/time_group_entries.png)

## Add times and dates

Each entry has an **Entry Type**, an optional **Name** (for example `Independence Day`) and an optional **Time From** and **Time To**. Leave both times empty to cover the whole day.

### Standard

A range of times, week days, days of the month and months, for example Monday to Friday, 9:00 to 17:00. Set both ends of a range, or leave both as **Any**.

### Relative day

*Available from SwitchBoard 1.24.0.*

One week day in a month, such as the fourth Thursday of November or the last Monday of May. Choose the **Occurrence** (First to Fourth, or Last), the **Week Day** and the **Month**. The date moves each year on its own, so a holiday like Thanksgiving is set once and stays right.

![Adding a relative day](/images/docs/time_groups/add_relative_day.png)

**Last** isn't offered for February, because February's last week changes in leap years. Use First to Fourth instead.

### Fixed date

*Available from SwitchBoard 1.24.0.*

The same date every year, such as July 4. Choose the **Month** and **Day**, then what happens when the date falls on a weekend:

- **Keep the date**: only the date itself.
- **Also the nearest weekday (Saturday to Friday, Sunday to Monday)**: the usual rule for US federal holidays.
- **Also the next Monday**
- **Also the previous Friday**

![Adding a fixed date](/images/docs/time_groups/add_fixed_date.png)

The observed weekday is added for you. The date and its observed days are listed in one row, and removing the row removes them all.

February 29 only happens in leap years, so it can only use **Keep the date**.

## Times follow the phone system's clock

Entries match the time on your phone system, not the time zone of the person who set them up. If your callers are in a different time zone from your phone system, ask your administrator which time zone it uses before you set opening hours.

## Use a Time Group

Go to `Settings` -> `Phone System` -> `Time Conditions`, create a Time Condition, choose the Time Group, and set **Destination When Matched** and **Destination When Not Matched**. Then point an [inbound route](/docs/switchboard/inbound_routes/) or a [phone menu](/docs/switchboard/ivr/) option at the Time Condition.

A Time Group that a Time Condition still uses can't be deleted.
