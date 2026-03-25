# Understanding Tipping Behavior in Uber Eats: A Two-Stage Analysis

This project investigates whether driver identity affects customer tipping behavior in Uber Eats deliveries. I begin with a simple regression that appears to show a driver effect, then revise the modeling strategy by separating the decision to tip from the amount tipped. The main result is that the initial driver effect becomes much weaker once tipping is modeled as a two-stage process.

## Motivation

This project started in a very simple and honest way.

I was working as an Uber Eats driver and began noticing what felt like a pattern:
some drivers seemed to receive higher tips than others.

So naturally, I wanted to check if this was actually true — or just a perception.

At first, I approached it like a typical data problem:
run a regression, control for a few variables, and look at the results.

And the result looked convincing.

But something about it didn’t feel right.

---

## Data

The dataset comes from my own real-world experience — I collected it myself while doing Uber Eats deliveries.

Each row represents a delivery and includes:
- tip amount
- distance and duration
- fare
- number of deliveries (stacked orders)
- time features (weekday, part of day)
- driver identifier
- geographic coordinates

Because the data is not curated and comes directly from real deliveries,
it reflects actual behavior — including all the noise and imperfections of real life.

---

## First attempt (what I initially found)

I started with a simple model:

tip ~ driver + delivery characteristics

The result suggested that the driver variable was statistically significant.

In plain terms, it looked like:
one driver consistently received higher tips than the other

At that point, it was tempting to stop there and accept the result.

But this is where the project really started.

---

## What felt wrong

The more I thought about it, the more I realized something important:

A tip of 0 is not just a “small tip”.

It’s a completely different decision.

It means the customer chose not to tip at all.

By putting zero tips and positive tips into the same regression,
I was forcing two different behaviors into one number:
- the decision to tip  
- the amount of the tip  

That didn’t reflect how tipping actually works.

---

## Rethinking the problem

So I changed the approach.

Instead of treating everything as one outcome,
I split the problem into two steps:

### Stage 1 — Do customers tip at all?
(Logistic regression)

### Stage 2 — If they tip, how much do they give?
(OLS regression on tip > 0)

This way, I could model the decision and the amount separately.

---

## What I found after fixing the model

Once I did this, the picture changed quite a bit:

- About 95% of orders include a tip  
- There is very little difference between drivers in whether they receive a tip  
- Raw averages still differ  
- But after controlling for delivery conditions:
   the difference becomes smaller  
   and no longer statistically convincing  

So the strong “driver effect” I saw at first was mostly gone.

---

## What this means

The first model made it seem like driver identity mattered a lot.

But after asking the question more carefully,
that conclusion didn’t really hold.

This was probably the most important moment in the project for me.

 It showed that the result wasn’t wrong because of the data  
 it was wrong because of how I modeled the problem

---

## Limitations

This is observational data, so I’m not claiming any causal relationship.

There are many things I cannot observe or control for:
- customer preferences  
- neighborhood differences  
- which orders each driver accepts  

So the results should be understood as associations, not cause-and-effect.

---

## Takeaway

This project ended up being less about tipping itself,
and more about how easy it is to get misleading results
when the model doesn’t match the real-world process.

The biggest lesson for me was:

 You can get a “significant” result and still be asking the wrong question.

---

## Repository Structure

- `notebooks/01_data_preparation.ipynb` — data cleaning and feature engineering  
- `notebooks/02_eda.ipynb` — exploratory analysis  
- `notebooks/03.0_statistical_tests.ipynb` — initial (single-model) analysis  
- `notebooks/03.1_statistical_tests.ipynb` — two-stage model  
- `data/` — raw and processed data  

---

## Setup

To run this project, install the following libraries:

- pandas  
- numpy  
- matplotlib  
- seaborn  
- scipy  
- statsmodels  
- holidays  
- geopy (optional)  
- jupyter  

### Install everything with:

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels holidays geopy jupyter



