# HR Analytics Dashboard

An interactive multi-view HR analytics report covering **1,473 employees**, attrition patterns, compensation metrics, promotion delays, training tenure, salary slabs, and performance ratings across filtered and unfiltered views.

## Dashboard Previews

### View 1: Attrition & Income Overview
<img width="917" height="507" alt="hr analytics 3 pdf" src="https://github.com/user-attachments/assets/a344269a-5c98-442f-906e-edb984eb527d" />
<img width="921" height="510" alt="hr analytics 4 pdf" src="https://github.com/user-attachments/assets/9b196651-06c1-460b-b76b-c693ed8124e3" />


### View 2: Compensation, Promotion Delay & Training
<img width="915" height="508" alt="hr analytics 5 pdf" src="https://github.com/user-attachments/assets/da78909e-6784-4271-9f2a-6e0bb7a17d6c" />
<img width="904" height="505" alt="hr analytics 6 pdf" src="https://github.com/user-attachments/assets/b60c0def-811b-4ac1-8009-3dd22e9a882e" />

### View 3: Tenure, Salary Slabs & Ratings
<img width="907" height="513" alt="hr analytics 7 pdf" src="https://github.com/user-attachments/assets/f5c877d6-1ab3-4852-9c88-57ebbab0a6ff" />
<img width="906" height="502" alt="hr analytics 8 pdf" src="https://github.com/user-attachments/assets/b9443bca-c0d9-4722-b36f-4e6e3985f509" />

## Key Metrics & Views

| View | Primary Filters / Slicers | Key Metrics Shown |
| :--- | :--- | :--- |
| **Attrition & Income Overview** | Job Role, Gender, Marital Status, Metric MonthlyIncome, Department | Monthly Income total `95,74,837.00` (filtered `Manager / Female / Married / R&D`: `1,98,079.00`); Overtime attrition `1,236` (No) vs `237` (Yes); YearsAtCompany KPI `10.31K` (filtered `19.57K`); Salary hike share `19K` (`84.03%`) No vs `4K` (`15.97%`) Yes |
| **Pay, Promotion & Training** | MonthlyPay_JobMarital, Promotion Delay vs Tenure, Stock Option vs Hours, Training by Tenure & 18+ | MonthlyPay area trends (`2.8M` / `2.5M` in default; `24K–27K` in `Max` view); Promotion delay peaks (`779` default, `370` in metric view); Stock Option vs Hours (`839` No / `330` Yes; `0.79` avg); Training tenure peak (`566`) |
| **Tenure, Salary Slabs & Ratings** | Involvement by Slab & Field, Years@JobRole, Rating-wise Exp | Count of MonthlyIncome `1,473`; Last SalarySlab `Upto 5K`; First SalarySlab `10K-15K`; Rating funnel `8.72K` (Rating 3) & `1.60K` (Rating 4) (avg ratings `7.00` & `7.06`) |

## Interactive Controls

- **Overview Page:** `Job Role`, `Gender`, `Marital Status`, `Metric MonthlyIncome`, `Department`
- **Compensation & Tenure Page:** `MonthlyPay_JobMarital`, `Promotion Delay vs Tenure`, `Stock Option vs Hours`, `Training by Tenure & 18+`
- **Demographics & Ratings Page:** `Involvement by Slab & Field`, `Years@JobRole`, `Rating-wise Exp` (plus back navigation button)

## Key Takeaways

- **Attrition & Overtime:** Overtime records drop sharply from `1,236` (`No`) to `237` (`Yes`), while salary-hike volume is heavily concentrated in non-attrition records (`84.03%`).
- **Role & Pay Concentration:** Sales Executive (`22,57,315.00`) leads the total income table in the unfiltered view, and `Sales Executive` (`2.44K`, `23.69%`) holds the largest share in the default `Years@JobRole` breakdown.
- **Salary Slab Distribution:** Employee counts cluster most heavily in `Upto 5K` (led by Life Sciences `842` and Medical `694`) and `5K-10K`, before tapering in `15K+`.
- **Dynamic Slicer Behavior:** Switching aggregations (`Sum` to `Max`/`Average`) updates both KPI cards and chart scales cleanly—for example, `Manager` income narrows to `1,98,079.00` under `Female / Married / Research & Development`.
