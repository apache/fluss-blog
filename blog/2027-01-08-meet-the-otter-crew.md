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

Otters are curious, playful and at home in a fast current. 🌊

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

The Otter Crew gets its boards from a surf shop with several stores along the coast. Customers can purchase equipment online, rent boards at the beach and return them at any location.

Behind the scenes, different applications manage customers, orders, payments, rentals and inventory. Much of the same information is needed across the business, although each application uses it differently.

A store manager wants to follow rental activity throughout the day. The online shop needs current equipment availability. An analyst wants to compare demand across previous summers, while an AI assistant needs to know which boards a customer has rented before.

With Apache Fluss, these applications can share continuously updated tables, while independent compute engines process and query the data according to their requirements.

### Real-time Analytics

On a busy summer weekend, the shop wants to follow sales, rental activity and equipment availability across all its locations.

A sudden increase in cancellations, a drop in completed payments or an unexpected surge in rental activity can easily go unnoticed in an end-of-day report.

The shop records these events in Fluss columnar log tables. Streaming engines continuously process incoming events to calculate metrics such as rental volumes, revenue and cancellation rates over recent time windows.

The results are maintained in Fluss primary key tables and shared across dashboards, applications and alerting services. Store managers can follow activity throughout the day, while automated alerts notify them of unusual changes.

![Events flow into Fluss log tables. Apache Flink processes the stream and writes results to Fluss for analytics engines and dashboards.](assets/otter_crew/real-time-analytics.webp)

### Streaming Warehouse

A customer rents a board at South Beach and returns it at North Beach. The board is now at a different location, but it will only become available for the next customer once it passes inspection.

The information needed to determine its availability is spread across several systems managing equipment, rentals, store locations and inspections.

In a traditional data warehouse, these relationships are often reconstructed through scheduled transformation jobs. By the time the inventory table is refreshed, the board may already have been rented again.

With Apache Fluss, these datasets can be maintained as shared primary key tables. Streaming engines consume their changes and incrementally maintain related tables, including current inventory, customer profiles and equipment utilization.

Using [delta joins](https://fluss.apache.org/docs/engine-flink/delta-joins/), supported engines can retrieve matching records directly from Fluss as changes arrive on either side of a join. [Secondary indexes](https://fluss.apache.org/docs/next/table-design/secondary-indexes/) also allow applications to find records using attributes other than their primary keys, such as all available beginner boards at North Beach.

The same inventory table can serve the rental desk, the online store and other applications that need up-to-date equipment availability.

![Shared Fluss tables support Flink SQL joins, deduplication and windowed aggregations. Result tables feed live profiles, business metrics and the lakehouse.](assets/otter_crew/streaming-warehouse.webp)

### Real-time Lakehouse

A local surfing competition brings hundreds of visitors to North Beach. By mid-morning, rental activity is already considerably higher than usual.

Paddle wants to understand how today’s demand compares with previous competitions and similar weekends throughout the summer. Should the shop move additional equipment from nearby locations before the afternoon rush?

The historical rental data is already available in the lakehouse. The latest checkouts, returns and reservations are still arriving in Fluss.

Through [Lakestream](https://fluss.apache.org/docs/concepts/streamhouse-and-lakestream/), Fluss brings streaming and historical data together under a single logical table. Data is periodically [tiered into the lakehouse](https://fluss.apache.org/docs/maintenance/tiered-storage/lakehouse-storage/), while compatible query engines can combine historical records with the latest changes in Fluss through union reads.

The shop can compare today’s rental activity with previous events as the competition unfolds, without waiting for the next lakehouse update.

![Paddle follows a stream into Fluss. Lakestream connects recent data with lakehouse storage such as Apache Iceberg and Apache Paimon.](assets/otter_crew/real-time-lakehouse.webp)

### Real-time AI and Context

“I liked the board I rented last time. Is there one like it near me?”

The model and size from the customer’s last rental might still be useful months later. The number of boards on the rack can change while the customer is typing.

To answer the question, an AI assistant needs access to both the customer’s rental history and current inventory across nearby stores.

Much of this information is already available in the shared tables maintained in Fluss. The application can retrieve the customer’s previous rental preferences through a primary key lookup and check which nearby locations have matching equipment available.

As customers rent and return boards, the underlying inventory is continuously updated. The same data serving the rental desk and online store can also provide real-time context for AI applications and agents.

The assistant can recommend a nearby location, while the rental system remains responsible for confirming availability and completing the reservation.

![Applications retrieve current profiles and entity state from Fluss to personalize responses and recommendations.](assets/otter_crew/real-time-ai-and-context.webp)

## See You Downstream!

If you’re putting together a demo, writing a tutorial or preparing a talk about Fluss, we’d love to see where you take the crew next. You can download the artwork from the [Otter Crew page](https://fluss.apache.org/community/fluss-mascots/).

Share your sketches, slides or examples with the [Fluss community](https://fluss.apache.org/community/welcome/), or [join us on GitHub](https://github.com/apache/fluss).

![Ripple, Pebble and Paddle ride their surfboards together through a mountain river.](assets/otter_crew/in-action.webp)

**Which member of the Otter Crew is your favorite?**

Three Otters. One Data Current.

Thanks to our friends in the Apache Doris community, whose [introduction of the D-Crew](https://doris.apache.org/blog/meet-d-crew-apache-doris-mascot-family/) inspired us to create the Otter Crew.
