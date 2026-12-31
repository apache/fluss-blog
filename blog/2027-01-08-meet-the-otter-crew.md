---
slug: meet-the-otter-crew
title: "Meet the Otter Crew: The Apache Fluss Mascot Family"
date: 2027-01-08
authors: [giannis]
tags: [announcement]
image: ./assets/otter_crew/meet-the-otter-crew.webp
description: "Meet Ripple, Pebble and Paddle, the Apache Fluss mascots, and follow them through a surf shop to see how Fluss works with streaming data."
---

**Three Otters. One Data Current.**

**Fluss** means “river” in German. That gave us a good place to start looking for a mascot. We ended up with three.

Meet **Ripple, Pebble and Paddle**, the Otter Crew.

Ripple is already in the water. Pebble is making sure everyone has a board. Paddle has packed binoculars for a trip just around the bend.

![Ripple, Pebble and Paddle stand together with their blue, teal and purple surfboards.](assets/otter_crew/meet-the-otter-crew.webp)

Otters are curious, playful and at home in a fast current. The surfboards were our idea.

<!-- truncate -->

## Where Do Their Names Come From?

Drop a pebble into a river and watch the ripples spread. Dip a paddle into the water and you can follow them around the next bend.

That’s how the crew got their names. **Ripple** rides the current, **Pebble** keeps track of things on shore, and **Paddle** is always curious about where the river leads.

Fluss stores streaming data in tables. You can **follow changes as they arrive**, **look up the latest value** for a particular item or **compare what’s happening now with what happened last season**.

![Ripple takes a name from small waves, Pebble from stones on the riverbed, and Paddle from the tool used to steer a canoe.](assets/otter_crew/name-origins.webp)

## Who’s Who On The River?

![Ripple is the Stream Rider, Pebble the State Keeper and Paddle the Lakehouse Navigator.](assets/otter_crew/at-a-glance.webp)

### Ripple: The Stream Rider

By the time the others spot a wave, Ripple is halfway along it.

Ripple follows the **stream of events**. A Fluss [log table](https://fluss.apache.org/docs/) records each event as it arrives, so several applications can follow the same stream at their own pace.

### Pebble: The State Keeper

Pebble knows where to find the spare board, even when Ripple forgets to put it back.

A Fluss **primary key table** keeps the latest row for each key. An application can look up a board by its ID to see where it is. To follow the changes as boards move between locations, it can read the [changelog](https://fluss.apache.org/docs/table-design/virtual-tables/).

### Paddle: The Lakehouse Navigator

Trace the river on Paddle’s purple board and you’ll find a lake beyond the mountains. That’s where the crew’s navigator is headed, binoculars in hand.

Paddle connects **recent events with older records**. Fluss can store data in a [lakehouse](https://fluss.apache.org/docs/maintenance/tiered-storage/lakehouse-storage/), where teams keep it for longer-term analysis. A compatible compute engine can read that history alongside the latest events in Fluss.

## A Morning At The Surf Shop

The crew gets its boards from a surf shop with several stores along the coast. The shop sells boards online, rents them out on the beach and accepts returns at any location.

A board can leave one shop in the morning and come back to another in the afternoon. The rental desk, online store and stockroom all need to know about it, even though each uses different software.

Fluss stores the data in **shared tables**. A compute engine reads those tables, joins related records or calculates totals, and writes the results back. The diagrams show one of several engines that can work with Fluss.

### Real-time Analytics

The manager wants to know where the morning rush is building. Counting boards out on the water can be misleading. A beach full of all-day rentals might have a very quiet desk.

Ripple counts **new checkouts**. Each time a customer picks up a board, the shop appends an event to a Fluss columnar log table with the rental ID, board type, store and checkout time. **A return is a separate event.** It doesn’t erase the morning’s checkout.

A streaming engine counts distinct rentals started at each store in the past 30 minutes, using checkout time. As older checkouts leave the window, **the count falls even if nobody returns a board**. The engine writes the latest count to a **primary key table** in Fluss, one row per store, for the dashboard.

![Events flow into Fluss log tables. Apache Flink processes the stream and writes results to Fluss for analytics engines and dashboards.](assets/otter_crew/real-time-analytics.webp)

### Streaming Warehouse

A customer picks up a board at South Beach and drops it off at North Beach. The return tells Pebble where the board is. It still needs an inspection before anyone can rent it again.

The shop keeps two Fluss **primary key tables**, both keyed by board ID. The equipment register holds the model, size and board type. The rental system updates the second table with each board’s location and status, from “on rent” to “awaiting inspection” to “available.”

A streaming engine joins the two tables by board ID and writes one inventory row per board back to Fluss. With [delta joins](https://fluss.apache.org/docs/engine-flink/delta-joins/), the engine can **look up the matching row in the other table when either side changes**. A return updates the location. Passing inspection makes the board available at North Beach.

Staff rarely know the board ID when a customer asks for a beginner board. A [secondary index](https://fluss.apache.org/docs/next/table-design/secondary-indexes/) on location, board type and status lets them **look up all available beginner boards at North Beach**. If the index updates asynchronously, a newly available board can take a little longer to appear.

![Shared Fluss tables support Flink SQL joins, deduplication and windowed aggregations. Result tables feed live profiles, business metrics and the lakehouse.](assets/otter_crew/streaming-warehouse.webp)

### Real-time Lakehouse

North Beach keeps running out of beginner boards. Paddle wants to know whether the shop needs more boards or whether it could move some from South Beach.

Paddle starts with Ripple’s checkout history. With [Lakestream](https://fluss.apache.org/docs/maintenance/tiered-storage/lakehouse-storage/) enabled, Fluss periodically writes events to lakehouse tables in formats such as Apache Iceberg, Apache Paimon, Apache Hudi or Lance. Delta Lake support is on the Fluss [roadmap](https://fluss.apache.org/roadmap/).

**A query against the lakehouse alone misses checkouts since the last transfer.** An engine that supports [union reads](https://fluss.apache.org/docs/concepts/streamhouse-and-lakestream/) can read the stored history and the newer events in Fluss as **one logical table**. Paddle compares beginner board checkouts by beach over the same weeks each summer.

There’s a catch. Once the rack is empty, the shop can’t rent out another board. To see how much demand went unmet, Paddle also needs **a record of customers who asked for a board and left without one**.

![Paddle follows a stream into Fluss. Lakestream connects recent data with lakehouse storage such as Apache Iceberg and Apache Paimon.](assets/otter_crew/real-time-lakehouse.webp)

### Real-time AI and Context

“I liked the board I rented last time. Is there one like it near me?”

The model and size from the last rental might still be useful **months later**. The number of boards on the rack can change **while the customer is typing**.

The application looks up the customer’s last rental by customer ID in a Fluss profile table. It then checks a second table, keyed by store, model and size. A streaming engine keeps the available count for each combination up to date from Pebble’s inventory records.

**A fast lookup can still return old information.** If the last board just went out with Ripple, that checkout may still be on its way to Fluss. The shop tracks **how far the inventory feed is behind the rental system**. Checking when a board’s record last changed wouldn’t tell us much. The board may simply have sat on the rack all day.

If the delay exceeds the shop’s freshness limit or the application can’t verify it, the application checks directly with the rental system. Even when the feed is current, the assistant can only suggest a pickup location. **The rental system must confirm the reservation.**

![Applications retrieve current profiles and entity state from Fluss to personalize responses and recommendations.](assets/otter_crew/real-time-ai-and-context.webp)

## See You Downstream!

If you’re putting together a demo, writing a tutorial or preparing a talk about Fluss, we’d love to see where you take the crew next. You can download the artwork from the [Otter Crew page](https://fluss.apache.org/community/fluss-mascots/).

Share your sketches, slides or examples with the [Fluss community](https://fluss.apache.org/community/welcome/), or [join us on GitHub](https://github.com/apache/fluss).

![Ripple, Pebble and Paddle ride their surfboards together through a mountain river.](assets/otter_crew/in-action.webp)

**Which member of the Otter Crew is your favorite?**

Three Otters. One Data Current.

Thanks to our friends in the Apache Doris community, whose [introduction of the D-Crew](https://doris.apache.org/blog/meet-d-crew-apache-doris-mascot-family/) inspired us to create the Otter Crew.
