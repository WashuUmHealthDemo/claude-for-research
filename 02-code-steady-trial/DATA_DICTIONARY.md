# STEADY data dictionary (synthetic training data)

## participants.csv
| column | meaning |
|---|---|
| pid | participant ID (P001–P120) |
| arm | `app` (sleep & stress program) or `control` (attention-control tips app) |
| age | years |
| sex | self-reported sex |
| role | Graduate student, Resident/fellow, Research staff, Nurse |
| site | Danforth or Medical Campus |
| pss_baseline / pss_week8 | Perceived Stress Scale (0–40, higher = more stress) |
| phq9_baseline / phq9_week4 / phq9_week8 | PHQ-9 depressive symptoms (0–27) |
| gad7_baseline / gad7_week8 | GAD-7 anxiety symptoms (0–21) |
| app_sessions_completed | sessions completed out of 56 (adherence) |
| dropped_out | 1 = withdrew before week 8 |

## daily_wearable.csv
| column | meaning |
|---|---|
| pid, study_day | participant, day 1–56 |
| sleep_minutes | total sleep time that night (minutes) |
| sleep_efficiency | % of time in bed asleep |
| steps | daily step count |
| resting_hr | resting heart rate (bpm) |

## ema_prompts.csv
| column | meaning |
|---|---|
| pid, study_day, prompt_number | 3 prompts per day |
| responded | 1 = participant answered |
| mood_1to7 | 1 = very bad, 7 = very good (blank if no response) |
| stress_1to7 | 1 = not at all, 7 = extremely (blank if no response) |
