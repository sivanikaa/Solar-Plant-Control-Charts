# Operations log: solar plants, July to October 2026

Dhoopkiran Mini-Grids (fictional). Kept by the operations supervisor for the 12 mini-grid solar plants (MG-01 to MG-12). Copied as written; nothing has been checked against the data.

## How the numbers are collected

- Every evening at sunset the village operator reads the solar meter (kWh produced by the array that day) and types it into the shared sheet with their operator code. That sheet is `plant_daily_log.csv`.
- Each block has one weather station that records the day's sunshine on a flat panel (irradiance, kWh per square metre). That is `block_irradiance.csv`. All plants in a block use their block's station.
- When a plant makes less solar energy than it should, the evening load is covered from the diesel back-up generator. The cost of that back-up energy is on `backup_cost_card.csv`.
- To compare days with different weather, the company uses a **performance index (PI)**: the meter reading divided by what the plant should make that day.

  PI = meter_kwh ÷ (irradiance_kwh_m2 × array_kwp × design_pr)

  A healthy plant has a PI close to 1.00. The company's target is an average PI between 0.97 and 1.03.

## Log

| Date | Plant | Note |
| --- | --- | --- |
| 2026-07-01 | All | New season of daily monitoring starts. Operators to read the meter at sunset every day, including Sundays. |
| 2026-07-15 | All | Reminder sent to all operators: type the plant ID in capitals, with a full stop for decimals. |
| 2026-08-06 | MG-07 | Customers say the lights "flicker" and the supply "comes and goes" in the afternoon. Operator restarted the inverter on 10 Aug. Complaints continued. |
| 2026-08-22 | MG-06 | Battery bank topped up with distilled water during the routine visit. |
| 2026-08-25 | MG-07 | Service engineer replaced the inverter with a spare unit after a lightning surge earlier in the month. |
| 2026-09-01 | All | Diesel price revised. Back-up cost card D-26B starts today (see `backup_cost_card.csv`). |
| 2026-09-02 | MG-10 | New operator joins. New operator code. |
| 2026-09-14 | MG-03 | Plant switched off on 14 and 15 Sep while the battery bank was replaced. No meter reading on either day. |
| 2026-09-30 | MG-08 | One customer complained that the bill was too high. Billing office checked the customer's meter and found it correct. |
| 2026-10-06 | MG-12 | Service engineer replaced the inverter cooling fan after the operator said the plant "makes less in the afternoon". |
| 2026-10-20 | All | Operations manager asks for a review of all 12 plants before the winter season. Asks for the money involved, not just charts. |
