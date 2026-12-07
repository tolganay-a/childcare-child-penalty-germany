# The Part-Time Trap?
### Why German mothers rarely work full-time, and what it means for their careers

*An exploratory data analysis of childcare, mothers' working hours and the female career gap in Germany and the Nordic countries*

**Tolganay Aitkali** · M.Sc. International Economics and Economic Policy, Goethe University Frankfurt
**Tools:** Python (pandas, matplotlib) · Google Colab · OECD Family Database

---

## Why this matters

In Germany, motherhood still changes women's careers far more than fatherhood changes men's. Most German mothers *do* work, but many of them work part-time, often for years. Fewer hours today mean lower earnings, slower promotion and smaller pensions tomorrow. Over a working life, this gap in hours becomes a gap in careers.

Germany has invested heavily in childcare to close this gap. This project asks whether that has been enough, using the Nordic countries as a benchmark.

**Tolganay Aitkali** · M.Sc. International Economics and Economic Policy, Goethe University Frankfurt
**Tools:** Python (pandas, matplotlib) · Google Colab · OECD Family Database

---

## Key takeaways

- **Germany has no participation gap. It has an hours gap.** 76% of German mothers are employed, close to the Nordic level (78–82%), but almost half of them work part-time.
- **Germany has expanded childcare a lot.** Enrolment of under-3s rose from about 17% (2005) to 42% (2023), now slightly above Finland.
- **More childcare places alone do not mean more full-time work.** Germany and Finland have similar childcare coverage, yet the share of mothers working full-time differs by about 28 percentage points.

---

## Research question

> **How far can childcare expansion still reduce Germany's child penalty, and what else may be holding mothers' working hours back?**
The *child penalty* is the drop in women's earnings and employment after the birth of a child, and one of the main drivers of the gender gap in careers and pay. This project looks at one of its key channels: **mothers' working hours**.
>
## Data and method

| | |
|---|---|
| **Source** | OECD Family Database: LMF1.2 (maternal employment by part-time/full-time status), PF3.2 (enrolment in early childhood education and care) |
| **Sample** | Mothers aged 25–54 with at least one child aged 0–14; children aged 0–2 in childcare |
| **Period** | 2005–2024 (depending on data availability) |
| **Method** | Descriptive analysis: time trends, cross-country comparison, and a simple correlation across 27 OECD/EU countries |

Raw files are in [`/data`](data), the full analysis is in [`analysis.ipynb`](analysis.ipynb), and all charts are in [`/figures`](figures).

---

## Finding 1: A gap in hours, not in participation

In 2024, **76%** of German mothers were in work. That is close to Finland (78%) and only about 5 points below Denmark and Sweden (81–82%). The real difference is **how much** they work: in Germany, 36.5% of mothers work part-time and 39.8% full-time, while in the Nordic countries only 6–12% work part-time.

Over time, German mothers' full-time rate has risen from about 23% (2006) to 40% (2024), while part-time has stayed at around 37–42%. The gap is closing, but slowly.

![Mothers' employment by hours, 2024](figures/fig1b_snapshot.png)

![Part-time and full-time employment of mothers over time](figures/fig1_ptft_trend.png)

---

## Finding 2: Childcare has expanded, but full-time work has not followed

Germany has more than doubled childcare for under-3s since 2005, supported by the legal right to a childcare place from age 1 (August 2013). Today, Germany's enrolment rate is **slightly above Finland's**.

![Childcare enrolment of under-3s](figures/fig2a_enrolment_trend.png)

Yet only about **40%** of German mothers work full-time, compared with **68%** in Finland. Across 27 countries, childcare enrolment and mothers' full-time employment are almost unrelated (**r = 0.05**). Germany lies about 20 points below the cross-country trend. The Netherlands, which has the highest enrolment in the sample, has one of the lowest full-time rates.

![Same childcare, different hours worked](figures/fig2b_scatter.png)

**In short:** once childcare is available, something else seems to limit how many hours mothers work.

---

## What might explain the gap? Hypotheses for further research

The descriptive evidence points to several possible explanations. **These are hypotheses, not findings.** This analysis does not test them.

1. **Joint taxation of couples (*Ehegattensplitting*)** raises the marginal tax rate on the second earner's income, which reduces the financial return to working more hours.
2. **Minijobs** make small, tax-free part-time jobs attractive and may "lock in" low hours.
3. **Part-day childcare and school hours.** A childcare place does not equal full-day care, so enrolment can rise while care hours stay short.
4. **Social norms** around motherhood and the "male breadwinner / female part-time earner" model.

---

## Limitations

- **No causal claims.** All results are descriptive. The cross-country correlation shows association, not cause and effect.
- **Enrolment ≠ hours of care.** The OECD enrolment rate shows *whether* a child attends childcare, not *for how many hours*.
- **Different age groups.** Employment data covers mothers of children aged 0–14, while enrolment data covers children aged 0–2.
- **Comparability.** National surveys may define part-time work differently. There are also data gaps (e.g. Germany 2006–09 and 2011–14 for enrolment). Finland 2006–07 is excluded because about 40% of employed mothers had no recorded hours.
- **Part-time is not automatically a problem.** Some mothers prefer part-time work. The policy concern is the part of the gap that is *involuntary*, which this data cannot separate.

---

## Further research

This project is a first step. Next, I plan to examine the link between the hypotheses above and mothers' working hours more closely, for example by:

- adding the OECD indicator on **average weekly hours in childcare**, to compare care *intensity* rather than just enrolment;
- using **household microdata** (e.g. SOEP) to look at how second-earner taxation and minijobs relate to mothers' hours within Germany;
- applying an **event-study approach** to the child penalty (Kleven et al., 2019) to track how mothers' earnings and hours change after childbirth.

The goal is to move from description towards a more careful assessment of which policies could reduce the *undesired* part of the child penalty.

| **Period** | 2005–2024 (depending on data availability) |
| **Method** | Descriptive analysis: time trends, cross-country comparison, and a simple correlation across 27 OECD/EU countries |

Raw files are in [`/data`](data), the full analysis is in [`analysis.ipynb`](analysis.ipynb), and all charts are in [`/figures`](figures).

---

## Finding 1: A gap in hours, not in participation

In 2024, **76%** of German mothers were in work. That is close to Finland (78%) and only about 5 points below Denmark and Sweden (81–82%). The real difference is **how much** they work: in Germany, 36.5% of mothers work part-time and 39.8% full-time, while in the Nordic countries only 6–12% work part-time.

Over time, German mothers' full-time rate has risen from about 23% (2006) to 40% (2024), while part-time has stayed at around 37–42%. The gap is closing, but slowly.

![Mothers' employment by hours, 2024](figures/fig1b_snapshot.png)

![Part-time and full-time employment of mothers over time](figures/fig1_ptft_trend.png)

---

## Finding 2: Childcare has expanded, but full-time work has not followed

Germany has more than doubled childcare for under-3s since 2005, supported by the legal right to a childcare place from age 1 (August 2013). Today, Germany's enrolment rate is **slightly above Finland's**.

![Childcare enrolment of under-3s](figures/fig2a_enrolment_trend.png)

Yet only about **40%** of German mothers work full-time, compared with **68%** in Finland. Across 27 countries, childcare enrolment and mothers' full-time employment are almost unrelated (**r = 0.05**). Germany lies about 20 points below the cross-country trend. The Netherlands, which has the highest enrolment in the sample, has one of the lowest full-time rates.

![Same childcare, different hours](figures/fig2b_scatter.png)

**In short:** once childcare is available, something else seems to limit how many hours mothers work.

---

## What might explain the gap? Hypotheses for further research

The descriptive evidence points to several possible explanations. **These are hypotheses, not findings.** This analysis does not test them.

1. **Joint taxation of couples (*Ehegattensplitting*)** raises the marginal tax rate on the second earner's income, which reduces the financial return to working more hours.
2. **Minijobs** make small, tax-free part-time jobs attractive and may "lock in" low hours.
3. **Part-day childcare and school hours.** A childcare place does not equal full-day care, so enrolment can rise while care hours stay short.
4. **Social norms** around motherhood and the "male breadwinner / female part-time earner" model.

---

## Limitations

- **No causal claims.** All results are descriptive. The cross-country correlation shows association, not cause and effect.
- **Enrolment ≠ hours of care.** The OECD enrolment rate shows *whether* a child attends childcare, not *for how many hours*.
- **Different age groups.** Employment data covers mothers of children aged 0–14, while enrolment data covers children aged 0–2.
- **Comparability.** National surveys may define part-time work differently. There are also data gaps (e.g. Germany 2006–09 and 2011–14 for enrolment). Finland 2006–07 is excluded because about 40% of employed mothers had no recorded hours.
- **Part-time is not automatically a problem.** Some mothers prefer part-time work. The policy concern is the part of the gap that is *involuntary*, which this data cannot separate.

---

## Further research

This project is a first step. Next, I plan to examine the link between the hypotheses above and mothers' working hours more closely, for example by:

- adding the OECD indicator on **average weekly hours in childcare**, to compare care *intensity* rather than just enrolment;
- using **household microdata** (e.g. SOEP) to look at how second-earner taxation and minijobs relate to mothers' hours within Germany;
- applying an **event-study approach** to the child penalty (Kleven et al., 2019) to track how mothers' earnings and hours change after childbirth.

The goal is to move from description towards a more careful assessment of which policies could reduce the *undesired* part of the child penalty.

---
*Data: OECD Family Database (accessed November 2026). Feedback and suggestions are welcome.*

