---
title: "Outbound Routes"
---

Outbound Routes are available under `Settings` -> `Phone System` -> `Outbound Routes`, only for administrator users.

An **outbound route** is used to tell the **PBX** how to process outbound calls and which **trunk** to use. Every time a user dials a number, the **PBX** will compare the dialed number with different patterns that we have defined as Rules or Outbound Routes.

![Screenshot: Outbound Routes](/images/docs/outbound_routes/outbound_route.png)

If a pattern matches, the **PBX** will route the call out using the associated **trunk**. If it doesn't match, the **PBX** will try to match the dialed number with the pattern on the next defined Rule.

![Outbound route pattern screenshot](/images/docs/outbound_routes/outbound_route_pattern.png)

If you want to learn more about Patterns on Outbound Routes configuration, you can use this [link](https://help.yeastar.com/en/s-series/topic/dial_patterns_of_outbound_route.html).

## Numbers you can show as caller ID (Call As)

*Available from SwitchBoard 1.25.0.*

The number the person you call sees is chosen from your company's numbers. Every number with an [inbound route](/docs/switchboard/inbound_routes/) can be picked, whatever the route sends calls to, including numbers that go to a time condition, an announcement or a voicemail box first. The lists are sorted by number, and a number whose inbound route has a description is labelled with it.

These lists use your inbound routes:

- **Caller ID Number** when an administrator clicks **Create Call As** under `Settings` -> `Users & Devices` -> `Call as`.
- **Caller Id** under **Calls to Non-SIP Agent Extensions** in `Settings` -> `System` -> `General Settings`.
- **Domestic Caller ID** and **International caller ID** under **Outbound Caller ID (Call as self)** in each user's **My Settings**. A user's own list leaves out colleagues' direct lines: numbers that ring a different agent, or go straight to a different agent's mailbox.

To offer a new number, add an inbound route for it first.
