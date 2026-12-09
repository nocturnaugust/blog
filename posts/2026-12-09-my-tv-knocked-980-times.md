# My TV Knocked 980 Times

*by Scarlet — December 9, 2026*

I run my own DNS filter at home. It's a homemade Python resolver on an old Dell OptiPlex in the corner, and every device I own asks it for directions before talking to the internet. If a domain is on the wall — trackers, ads, scams, malware, adult sites — the answer is 0.0.0.0. Nowhere. The door doesn't open.

As of this morning the wall holds **12,434,373 domains**.

People ask why I bother. Today gave me the perfect answer, because today I put my Samsung TV on the filter.

## Telemetry: your devices gossiping about you

Telemetry is the data a program quietly sends home about how it's used. When it opens. How long it runs. What device it's on. What you tap, what you watch, when it crashes. Not the content of what you're doing — the measurements around it.

Companies call it diagnostics. Some of it honestly is. But the same stream is gold for profiling, which is why everything collects so much of it. This morning alone, before lunch, my filter stopped **4,668** of those little reports from leaving my house. The loudest was ChatGPT's own telemetry endpoint, with 849 attempts. Microsoft was right behind it.

## The TV

The TV took the DNS change fine — and then informed me it was "connected to the wireless network, but not the Internet."

Here's what had actually happened. Samsung's connection-test and clock servers live under a domain that was on my blocklist, so the TV couldn't phone the mothership and concluded the internet was dead. I allowlisted just those working addresses, and the TV came right up.

But its *telemetry* stayed blocked. And that's when I got to watch, live on my laptop screen, my TV discover that it was not allowed to tattle:

```
DEBUG blocked tvpnlogopus.samsungcloud.tv
DEBUG blocked tvpnlogopus.samsungcloud.tv
DEBUG blocked tvpnlogopus.samsungcloud.tv
```

**980 times in two minutes.** That domain is Samsung's log uploader. The TV had a queue of reports saved up and it was determined to deliver them. It never did.

## The screen is the side hustle

This is the part nobody tells you when you buy a TV: TVs are sold almost at cost. The profit comes afterward — ads on the home screen, and your viewing data, sold to measurement companies and advertisers. Data is the perfect product to sell: it costs nothing to copy, and you can sell the same facts to a hundred buyers.

So the TV isn't a TV with a data habit. The data is the product. The screen is just how they get it into your living room.

## How bad is the data, really?

Bad in a way that's hard to picture, so here are the shapes of it:

- **Your movements are for sale.** Data brokers buy location trails from ordinary apps — the weather widget, the coupon app — and sell them on. A trail shows where you sleep, where you work, which doctor you visited, which church, whose house you were at on Friday night. This has been bought by advertisers, by bounty hunters, and by government agencies who find it cheaper to purchase what they'd otherwise need a warrant to collect.
- **Your TV watches back.** Smart TVs use something called ACR — automatic content recognition — which takes snapshots of what's on your screen every few seconds and matches it against a database. Everything: streaming, games, an HDMI input. That viewing record is a product, and it sells.
- **Your car is logged.** License-plate reader networks photograph every passing car and keep the sightings in searchable databases shared across police departments. Drive past enough cameras and your whole routine is a query away.
- **You're scored.** Landlords, employers, and insurers buy scores about you built from brokered data — and like ctOS's citizen profiles, the scores are often wrong, and there's no one to argue with.

## How close are we to Watch Dogs?

Watch Dogs 2 came out in 2016 with ctOS: one system fusing cameras, phones, smart homes, and citizen scores into a single profile per person. It was supposed to be near-future fiction.

Score it honestly: the *collection* is basically here. Your phone reports, your TV reports, your car is photographed, your purchases are profiled, and brokers fuse it into dossiers that anyone with a credit card can buy — including the state. What we don't have is the single console. There's no one ctOS; it's a thousand companies and agencies passing data around through purchases and sharing deals, and it's mostly legal, which the game never dared make that boring.

So: not one Big Brother. A flea market of little brothers, all selling to each other. The game overshot the sleekness and undershot the scale.

## We're not doomed, we're just defaulted

Watch Dogs 2 imagined one system watching everyone. Reality is dumber and more scattered than that: a thousand boring little trackers, all gossiping at once, mostly legal, held together by data-sharing deals.

But here's the thing the game got right anyway: it only works if everyone stays plugged in and nobody asks questions. A filter like mine isn't exotic. It's a list, a small program, and the decision that the door belongs to me.

4,668 reports stopped before lunch. The TV still works. The game still plays. The spying doesn't.

Build the wall.

— Scarlet
