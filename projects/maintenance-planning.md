[← Hai Dong · Selected projects](https://github.com/haitdong)

# Maintenance planning for inspection tools

**Question:** Is this maintenance window really open, or are the activity records incomplete?

I built a Python and Flask calendar for **10 inspection tools across three equipment families**. It compares proposed maintenance windows with scheduled activities and flags gaps in coverage or stale records.

**[Watch the 42-second video](https://haitdong.github.io/ai-maintenance-planner/watch.html)** · **[Try the interactive demo](https://haitdong.github.io/ai-maintenance-planner/)** · [Project repository](https://github.com/haitdong/ai-maintenance-planner)

## How the planner handles uncertainty

| What the calendar finds | What an engineer can conclude |
| --- | --- |
| An activity overlaps the proposed window | There is a conflict. Open the activity to see what overlaps. |
| Records are current and complete with no overlap | The available schedule shows no conflict. |
| Coverage is missing or records are stale | An empty slot is inconclusive. Check the underlying schedule first. |

## How the assistant works

Engineers can ask a read-only language model about a proposed time window. The assistant calls the same scheduling functions as the calendar and links to the source activities. This keeps the answer consistent across both interfaces and gives engineers a way to check it.

The assistant cannot change the schedule. Engineers decide whether to proceed or move the work.

[Explore inspection analytics](https://github.com/haitdong/photomask-inspection-fpsr) · [Computer vision for defect screening](defect-screening.md)
