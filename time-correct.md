# Date & Time Format Issue – Carlos (Finance)

## Situation

Since the weekend, Carlos in Finance reported that his computer clock was displaying:

- **Date in day-first format** (e.g. `16/10/2026`)
- **Time in 24-hour format**

More critically, dates typed into the expenses spreadsheet were being **swapped** — for example, `03/04` was interpreted as the **3rd of April** instead of **March 4th**.

Carlos mentioned he had traveled to the **London office** the previous month, which was noted as potentially relevant (regional settings).

## Diagnosis

The behavior pointed to an incorrect **regional/language setting** on the machine, causing:

- Day-first date display
- 24-hour time format
- Ambiguous dates being misread by the spreadsheet (US vs. UK date interpretation)

## Resolution Steps

1. Opened **Settings** on the computer.
2. Navigated to **Language / Language & Region** settings.
3. Selected **English (United States)** as the language/region.
4. The clock and date format **corrected automatically**.
5. Verified date entry in the expenses spreadsheet now interprets dates correctly (e.g. `03/04` = March 4th).

## Outcome

- Date and time formats corrected to the expected US format.
- Date entry in the expenses spreadsheet now behaves correctly.
- Issue confirmed fixed.

## Notes

- The issue was caused by the system regional/language setting, likely changed during or after the London office trip.
- Changing the language/region to **English (US)** resolved both the display format and the spreadsheet date-swapping behavior.
- If the issue recurs, check **Language & Region** settings first.
