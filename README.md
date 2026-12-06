# What Actually Breaks

**84,715 owner complaints and 729 recall campaigns from NHTSA's public record, read year by year across 14 of the most common used cars.**

Read the write-up: **<https://alexenabled.github.io/what-actually-breaks/>**

## The problem with every "avoid this year" list

NHTSA publishes every complaint an owner files, free and with no key. It is where most used-car buying guides get their numbers. It has no denominator.

NHTSA does not publish sales figures, so a model year that sold 400,000 cars collects roughly twice the complaints of one that sold 200,000 *at identical quality*. Counts also climb with age: a 2014 car has had eleven years in which something could break and be reported; a 2023 car has had two.

> Rank model years by raw complaint count and you are partly ranking them by how many were built and how long they have been on the road.

## What survives: the mix

Of the complaints a model year *did* attract, what share name each component? A share does not care how many cars were sold, and it is far less sensitive to age than a count, because age inflates the numerator and the denominator together.

So each year is compared against **its own model's median year**, on component share. A year is flagged when one component takes at least 12% of that year's complaints, at least 25 complaints name it, the year has at least 100 complaints in total, and the share is at least 1.8× the model's median.

## Five of the 174 flags

| year and model | component | share | model median | ratio |
|---|---|---|---|---|
| 2023 Nissan Rogue | engine and cooling | 16.0% | 0.3% | **53.8×** |
| 2018–2019 Honda Civic | fuel system | ~15% | 0.5% | ~32× |
| 2016 Honda Accord | exterior lighting | 20.8% | 1.3% | **16.5×** |
| 2018 Nissan Rogue | service brakes | **41.5%** | 3.4% | 12.3× |
| 2015 Chevrolet Equinox | wipers | 36.9% | 3.3% | 11.2× |

The owner submissions name the cause within a few sentences each time — burnt-out daytime running light LEDs on the Accord, headlight delamination on the Altima, wipers stopping mid-downpour on the Equinox.

## Two traps in the data

**NHTSA renames cars between years.** A Honda Accord is `ACCORD` up to 2022 and `ACCORD SEDAN` plus `ACCORD HYBRID` from 2023. Ask for the wrong name and the API returns HTTP 400 — the same answer it gives for a year with no records. Trust that error and you silently lose the most recent model years, which are exactly the ones a buyer is looking at.

**A 400 is sometimes just a 400.** Caching it as "nothing on file" is worse than failing: it writes zeros into years that certainly have complaints, and nothing in the output says so.

## Do it yourself

```
api.nhtsa.gov/recalls/recallsByVehicle?make=honda&model=accord&modelYear=2016
api.nhtsa.gov/complaints/complaintsByVehicle?make=honda&model=accord&modelYear=2016
```

Count complaints per component per year, divide by that year's total, compare each year against the model's median. That is the whole method, and it beats ranking by count.

## The full set

One file per model — the year table, the flagged years, and verbatim owner complaints with their NHTSA record numbers — plus both tools, so you can run the same analysis on any car NHTSA holds.

**[What Actually Breaks — €29](https://appenable.gumroad.com/l/kmrriv)**

Every number in the write-up is reproducible from the two endpoints above without buying anything.

---

Not affiliated with NHTSA or any manufacturer. Nothing here is a safety recommendation: check a specific car's VIN against the manufacturer's recall lookup and have it inspected.

More measured notes: <https://alexenabled.github.io/>
