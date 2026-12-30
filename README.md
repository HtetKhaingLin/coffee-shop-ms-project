# Planning a coffee shop opening with Microsoft Project

**Project Management coursework** · Team 5 · Htet Khaing Lin, Thet Sandi and Zayar Htun

[Read the two-page case study](case-study.pdf) · [Explore the Microsoft Project screenshots](evidence.md) · [View the original presentation](course-presentation.pdf)

Our first schedule gave us 47 working days to plan, open and close out a simulated coffee shop project. Then we checked who was doing the work. Microsoft Project showed that the project manager and equipment supplier had more work than they could complete in the time available.

![The initial schedule took 47 days. Resource leveling added seven days and cleared both resource warnings. Estimated cost stayed at CZK 1,180,400.](images/leveling.svg)

## How we built the plan

We used Microsoft Project to organize **28 tasks across seven phases**, from market research to post-opening feedback. Three scheduling decisions shaped the plan.

| Decision | How we modeled it |
|---|---|
| When can renovation start? | We linked renovation to permit approval so work could begin only after approval. |
| Which activities can run in parallel? | We scheduled marketing alongside construction. The team could prepare the launch while contractors worked on the premises. |
| What has to be ready for opening? | We linked opening to completion of setup, staff training and initial stocking. We kept feedback and project closure after the grand opening. |

![Original Gantt chart showing dependencies, assigned resources and critical tasks in red](images/gantt.png)

The **critical path** included permits, renovation, equipment delivery and the opening events. We proposed applying for permits early and identifying backup suppliers because delays at these points could move the finish date.

## Why the schedule changed

We entered hourly rates for 11 work resources in the **Resource Sheet** and checked their assignments in **Resource Usage**. The project manager had 344 hours of work across the plan. To assess capacity, we needed to see when those hours fell.

| Before leveling | After leveling |
|---|---|
| ![Red warnings for the project manager and equipment supplier](images/resources-before.png) | ![Resource Sheet with both warnings cleared](images/resources-after.png) |

We used **resource leveling** to resolve the conflicts. The clearest example was construction and setup. Furniture delivery and coffee machine delivery each required three days from the same supplier. Both tasks still took three days after leveling, but the phase spanned **19 days instead of 15**.

[Compare the phase durations and costs side by side →](evidence.md#schedule-comparison)

## How we calculated costs

For renovation, we assigned the contractor team as a work resource and entered the renovation budget as a separate cost resource. Microsoft Project combined the two amounts in the task total.

| Renovation cost | Calculation | CZK |
|---|---|---:|
| Contractor time | 80 hours × CZK 700 per hour | 56,000 |
| Renovation budget | Cost resource assigned to the task | 300,000 |
| **Renovation task total** | | **356,000** |

Across the project, the five investment items totaled CZK 690,000. The remaining CZK 490,400 represented labor. [See the assignment screen and cost breakdown](evidence.md#cost-calculation).

## What I learned

I would use the **54-day plan** when discussing a completion date. The shorter schedule depended on availability we didn't have. Before committing to a real opening date, I would also check whether the extra week would add rent or other costs that the model didn't capture.

