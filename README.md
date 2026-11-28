# Assignment 4: Student Performance EDA and Duka Board Visual Report

Two engagements in one repository: **finding the story** (a county education office) and **telling it** (the Duka Electronics board).

| | Engagement 1: County education office | Engagement 2: Duka Electronics board |
|---|---|---|
| **Question** | Which learners are most at risk, and what is associated with better results? | Where should Duka focus in the second half of 2026? |
| **Data** | `student_performance.csv` (1,200 students, seed 55) | `duka_sales.csv` (1,000 orders, seed 2026) |
| **Work** | `student_eda.ipynb` (five EDA steps, Findings, Recommendations, Limitations) | `board_report.ipynb` (storyboard, charts, makeover, one-page report) and `dashboard.md` |
| **Output** | `figures/*.png` | `reports/duka_board_report.png`, Looker Studio dashboard |

## How to run

```bash
pip install -r requirements.txt
python generate_data.py          # writes student_performance.csv and duka_sales.csv
jupyter notebook                 # open each notebook, then Kernel > Restart & Run All
```

Run `student_eda.ipynb` and `board_report.ipynb` in any order, after `generate_data.py`. They write charts to `figures/` and `reports/`.

## Engagement 1: Five key EDA insights

1. **Study time is the strongest factor.** Weekly study hours correlates 0.70 with average score. The trend line gives **+2.1 points per extra weekly hour** (R² = 0.50).
2. **At Risk learners are a small group with a clear profile.** Only 99 of 1,200 students (8.2%) average below 60, and they are concentrated among low-study-time students (27% of public-school students in the lowest study quartile are At Risk, against 0.5% in the highest).
3. **Attendance matters, but less.** Attendance correlates 0.36 with average score: a real but moderate association.
4. **Private-school students score about 5.5 points higher, and the gap persists** in every attendance band and every study-hour quartile (3.6 to 7.8 points), so attendance and study time do not explain it.
5. **County and gender are weak guides.** Gender differs by under 0.2 points. County At Risk shares run from 6.4% (Nakuru) to 9.2% (Nairobi), but each rests on only 13 to 19 learners, too small a difference to act on.

**Recommendations:** (1) target the programme by low study time and low attendance, not by county or gender; (2) prioritise public schools within that targeting, and pilot with a comparison group so impact can be measured.

**Limitations:** all findings are associations, not causes. Data are a single snapshot of synthetic data, study hours are likely self-reported, only 99 students are At Risk, and the linear trend line explains only half the variation. See `student_eda.ipynb` for the full paragraph.

## Engagement 2: Board report

### One-page report

![Duka board report](reports/duka_board_report.png)

### Board Summary

Duka Electronics sold KES 71.8 million across 1,000 orders from January to June 2026. Revenue peaked in April and has slipped since, although the two quarters came out level at about KES 36 million each. Our income rests on a narrow base of products and places. Laptops and tablets are only two of our five products, yet they bring 85% of revenue, and laptops alone bring 58% from just 22% of orders. Nairobi delivers 36% of revenue. Beneath the level quarters, branches moved in opposite directions from the first quarter to the second: Eldoret grew 50%, while Mombasa fell 25% and Nakuru 27%. For the second half we recommend three things: keep laptops and tablets well stocked, work hard to recover Mombasa and Nakuru, and find out what helped Eldoret grow. We cannot yet say exactly why these shifts happened, so each step should be measured carefully before scaling it.

### Chart makeover

| Before | After |
|---|---|
| ![Before](figures/before.png) | ![After](figures/after.png) |

The explanation of each design change is in `board_report.ipynb`.

### Dashboard

See [`dashboard.md`](dashboard.md) for the Looker Studio link and screenshots.

## Repository contents

```text
README.md                 this file
generate_data.py          both data generators, unchanged (seeds 55 and 2026)
student_eda.ipynb         Engagement 1
board_report.ipynb        Engagement 2
dashboard.md              Looker Studio link and screenshots
duka_dashboard_data.csv   tidy data for the dashboard (written by board_report.ipynb)
requirements.txt
figures/                  EDA charts, before.png, after.png
reports/                  duka_board_report.png
```

All data are synthetic. No real customer or student data are used.
