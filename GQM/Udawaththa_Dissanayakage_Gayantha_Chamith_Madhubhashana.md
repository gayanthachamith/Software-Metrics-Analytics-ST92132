# GQM - Improve Product Quality

**Student:** Udawaththa Dissanayakage Gayantha Chamith Madhubhashana  
**Student ID:** ST92132

## Goal

Analyze the software product and its development results for the purpose of improving product quality with respect to defect frequency, defect severity, recurrence, and defect resolution, from the viewpoint of the development team, in the context of the current GitLab-managed project and its iterative development process.

## Questions and metrics

| Question | Metric | Definition |
|---|---|---|
| How many confirmed defects are reported in each sprint? | M1 - Defects per sprint | Count of confirmed bug issues created during the sprint. |
| What is the severity of reported defects? | M2 - High-severity defect count | Count and percentage of Critical/High bugs during the sprint. |
| How quickly are defects resolved? | M3 - Median resolution time | Median of issue close time minus issue creation time. |
| How often are defects reopened? | M4 - Reopened defect rate | Reopened bug issues / closed bug issues x 100%. |
| How many defects escape to later testing or production? | M5 - Escaped defects | Count of defects first discovered after the development/testing stage. |

## Step-by-step measurement plan

1. Agree on the meaning of a confirmed defect, severity levels, sprint dates, and escaped defect.
2. Use the first complete sprint as the baseline.
3. Label GitLab issues consistently (for example `bug`, `severity::high`, `severity::critical`, and a sprint/milestone).
4. At each sprint end, collect M1-M5 from GitLab issue data and issue history.
5. Calculate the same metrics with the same filters each sprint.
6. Compare each sprint against the baseline and inspect trends with the team.
7. Investigate context such as code changes, test coverage, release size, and changes in reporting behaviour.
8. Agree actions such as adding regression tests, improving reviews, or refactoring defect-prone areas.
9. Review the goal after four sprints and revise the model if the measures are not useful.

## Proposed target

After establishing the baseline, aim to reduce confirmed defects found during development and testing by at least 20% over the next four sprints, without increasing escaped or Critical/High-severity defects. This is a target to be validated by the team, not a reported result.

## Data quality and interpretation

Do not use one metric to rank individual developers. A rise in reported defects may reflect better testing or reporting rather than worse code. Record the measurement period, filters, and any data limitations each time.
