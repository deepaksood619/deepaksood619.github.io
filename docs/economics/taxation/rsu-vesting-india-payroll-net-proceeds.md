---
slug: /economics/taxation/rsu-vesting-india-payroll-net-proceeds
title: Foreign RSU Vesting in Indian Payroll - Perk, Net Proceeds and Who Gets the Tax
description: How an Indian employer of a US-listed company taxes RSUs at vesting - the ESOP/RSU Perk, the Net Proceeds/Withholding earnings line on the payslip, and why the withheld-share tax goes to India, not the US
created: 2026-11-24
updated: 2026-11-24
---
Source: an employer HR/payroll FAQ for India (IBM India), 2026. The mechanics are general for Indian subsidiaries of US companies that withhold shares at vest, but check your own employer's FAQ for rates and timing.

## What happens at vest

1. **Perquisite is taxed as salary.** Taxable value = FMV x exchange rate x units released. For listed foreign stock the FMV is set by an Indian merchant banker (month-end rate, applied the following month), not the release price; the INR rate is the finance-published rate on the vest date. It shows on the payslip under *Perk Details* as "ESOP/RSU Perk" and is **not cash**.
2. **Tax is deducted in payroll.** A one-time perk tax at a higher rate (based on your taxable income slab, plus surcharge/cess) is included in the *Income Tax* deduction.
3. **Units are withheld and sold to fund it.** The company withholds part of the released units, sells them at market, and credits the proceeds through payroll as an **earnings line** ("Net Proceeds/Withholding" or "ESOP/RSU Net Proceeds"). It is a **non-taxable payroll head**, so the same value is not taxed twice (once as perk, once as pay).
4. **Settle-up.** Net proceeds offset the perk tax; if more was withheld than the tax due, the balance reaches the employee as a refund (effectively cash in hand).

Worked example from the FAQ: 10 units vest, FMV $180, release price $182. Perk = 10 x 180 = $1,800. 4 units withheld and sold = $728 net proceeds. Tax at 30.9% = $556.20, covered by the $728; the $171.80 balance is returned to the employee.

## Reading the payslip

- *Net Proceeds/Withholding* appears in **Earnings** and is added to pay, but it is used up by the higher *Income Tax* deduction in the same month, so take-home stays roughly flat in a vest month (e.g. in-hand about 3.9 L both with and without a vest). What changes is the tax line and gross: Taxes jump, and any ratio of tax to (in-hand + tax) is inflated that month by the withheld-share value, so don't read it as a real tax rate.
- Perk value sits in Perk Details only; the perk tax sits inside Income Tax.
- The vest is often reflected in payroll a month after the broker shows the release (month-end FMV rate is used in the following month).
- Shares actually delivered to your broker account are **net** of the withheld units, so the withheld part only appears as this payroll credit. Counting delivered shares plus payroll net proceeds covers the whole vest; they are not double counting.

## Who gets the tax - India, not the US

The tax on the withheld shares is **Indian income tax**, deducted by the Indian employer as TDS on salary and deposited with the Indian Income Tax Department. It appears in your Form 16 and Form 26AS/AIS under the employer's TAN. The broker's account (e.g. Morgan Stanley StockPlan) may label the withholding "federal tax", but per the FAQ that label reflects tax for the employee's country, not the US. Any over- or under-withholding is settled when you file your Indian ITR. Related but separate: US-listed stock still pays US withholding on **dividends** (treaty rate) and capital gains on later sales are taxed in India (see [Taxation - Foreign](economics/taxation/taxation-foreign.md)).

## Checking it against the broker statement (Morgan Stanley StockPlan)

- On each release the statement shows units released, units withheld ("Withhold shares to cover taxes"), and a line labelled **Federal Tax** equal to withheld units x release price. For an India-payroll employee this is the Indian perk tax funded by the withheld shares, not US tax. Tell-tales: the withheld percentage is just whole units withheld / units released (e.g. 5/14 = 35.7%, 6/14 = 42.9%), rounded up to whole shares - it is **not the tax rate**, and not a flat US 30% either; the actual perk tax is your marginal Indian rate (30% + surcharge + 4% cess) and the overshoot returns through payroll inside the net-proceeds line. No "IRS Nonresident Alien Withholding" line appears against the release, and the payslip's perk and net-proceeds figures reconcile to the statement (perk = gross release value x INR rate; net proceeds = withheld value x INR rate).
- US tax does appear on **dividends** of the US-listed stock ("IRS Nonresident Alien Withholding"). Without a certified **W-8BEN** the rate is 30%; with an India treaty claim it is 25%. Certifying later triggers a refund notice and a cash deposit of the excess in the stock-plan account.
- **Form 67 (foreign tax credit)** is only for tax actually paid to the foreign government - i.e. that dividend withholding, not the RSU shares sold for Indian payroll. Do not claim the RSU withholding as a foreign credit; it is already in Form 16/26AS. Form 67 must be filed before the ITR; Form 1042-S (issued by about 15 March) is the proof. A W-8BEN generally stays valid until the end of the third calendar year after signing.
- Generic text found online claiming "federal tax" on RSUs can be credited via Form 67 should be checked against the actual statement first - one such text quoted a figure (exactly 40% of gross) that was not on the statement.

## Related

- [ESOP Exercise Tax and the Dry Tax Trap in India](economics/taxation/esop-exercise-tax-dry-tax-trap-india.md)
- [Taxation - Foreign](economics/taxation/taxation-foreign.md)
