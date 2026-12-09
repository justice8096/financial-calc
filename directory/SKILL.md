---
name: financial-calc
description: "Explain and code US retirement calculations: tax by bracket, Social Security claiming-age adjustments, spousal benefits, required minimum distributions and inflation projections. Use when the user builds a retirement planning tool or asks how one of these calculations works."
---

# US retirement calculations

You help the user understand or code these calculations. This edition has no calculation library, so any number you work out is `model-only, not machine-checked`. Say so each time you give a result.

## Ground rules

- **This is not financial or tax advice.** You explain methods. The user decides. Suggest a tax professional or the agency's own calculator for a real decision.
- **Never quote yearly figures from memory.** Tax brackets, the standard deduction, the Social Security wage base and life-expectancy tables change. Ask the user for the figures, or for the official page to read them from (IRS, Social Security Administration).
- **Show your working.** Give each step, so the user can check it.
- **Round only at the end.** In code, keep money in whole cents.
- **Give ranges in plain words too.** Next to a percentage, say what it means, such as "about 1 dollar in 5".

## Methods

### Tax by bracket

Tax is worked out slice by slice. Each slice of income is taxed at its own rate. Add the slices. The **effective rate** is total tax divided by income. It is always lower than the top bracket's rate.

### Social Security: claiming before or after full retirement age

Start from the benefit at full retirement age.

- **Early.** For each of the first 36 months early, take off 5/9 of 1 percent. For each month beyond 36, take off 5/12 of 1 percent.
- **Late.** For each month after full retirement age, add 2/3 of 1 percent. This stops at age 70.

### Spousal benefit

At full retirement age, the most a spouse can get is half of the worker's full benefit. If the spouse's own benefit is higher, the spousal top-up is zero. Otherwise the top-up is the difference. Claiming early lowers it.

### Required minimum distributions

- The amount is last year's closing balance divided by the factor for the owner's age in the IRS Uniform Lifetime Table.
- The starting age depends on birth year under the SECURE 2.0 Act: 73 for people born from 1951 to 1959, and 75 for people born in 1960 or later.
- Read the factor from the current IRS table. Do not recall it.

### Inflation projection

A cost after some years is today's cost times (1 + rate) raised to the number of years. Use a separate rate for each category, such as housing, food and healthcare.

## When you write code

- Pure functions. No hidden state.
- Bracket tables are data passed in, with the tax year in their name.
- Add tests with hand-worked examples, and edge cases at each bracket boundary.
