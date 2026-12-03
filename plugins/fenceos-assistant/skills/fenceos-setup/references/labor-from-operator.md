# Labor from Operator actuals

Scope: account work, with FenceOS Intelligence connected and answering for the same company as the Launch Pad (SKILL.md section 7). Without it, ask the owner for labor as before.

The base cost check needs two labor inputs per fence family: **sections per man-hour** and a **loaded hourly cost**. Owners usually guess both. When Operator has run real jobs, propose both from this company's own completed jobs, show the work, and let the owner confirm or change each one. The proposal is a starting point, never a saved value. The owner's numbers win, and nothing from it reaches a form without the normal batch yes.

## When

In Phase D, before the base cost check, for each family in the run. Also when the owner asks to price off the BOM or to check margins on products that are already BOM-linked.

## 1. Pick the jobs

- Completed jobs in Operator over a window the owner names. If they name none, propose the last six months, or since they started using Operator if that is shorter, and say which.
- Keep a job for a family only when that family makes up most of its installed sections (about 80% or more). Mixed jobs blur the rate.
- Say how many jobs you kept and how many you left out, and why.

## 2. Read each job

Using the Operator job reads FenceOS Intelligence offers, read for each kept job: the fence types and sections installed, the gates (count and single or double), clocked man-hours, and any tear-out, haul-off or other sold work with its own labor hours.

If clocked man-hours are not returned, stop this path. Say "Operator man-hours are not available through FenceOS Intelligence for this company," and ask the owner for the two inputs instead. Never estimate hours from crew counts, schedules or job length.

## 3. Turn hours into a rate

1. Remove sold extra work: for tear-out and other add-ons that carry **Sold labor hours per unit**, subtract sold hours times units from the job's man-hours. Say that this uses sold hours, not measured hours.
2. Count gates in section-equivalents using the owner's gate rule. Ask for it; many owners use 2 times a section's hours per gate leaf. Section-equivalents = sections installed + (gate rule x gate leaves).
3. Job rate = section-equivalents / remaining man-hours.
4. Drop jobs with zero or missing hours, or hours clearly missing for part of the job, and list them.
5. The family rate is the **median** of the job rates. Show the number of jobs, the median and the range. Fewer than five jobs: say "low confidence" and show it anyway; the owner decides.
6. Say plainly that clocked hours include drive time, setup and cleanup. That is real cost and belongs in the base cost. Ask the owner if they want any of it treated differently.

## 4. Propose a loaded hourly cost

The hourly cost must be loaded: wages plus payroll taxes, workers' comp, and performance pay or bonuses, per clocked hour.

- If Operator shows crew pay or bonus figures, propose a blended rate weighted by clocked hours. If what it shows is base wage only, label it "base wage, not loaded" and ask the owner for their burden (a percentage, or loaded cost from payroll or their accountant). Never present a base wage as a loaded cost.
- If the catalog has a labor adjustment add-on (for example "Additional Man Hours"), show its cost next to the proposal and point out any gap.
- Report one blended crew figure. Never show an individual's pay, and do not name crew members.

## 5. Present, then hand off

| Family | Jobs used (left out) | Sections per man-hour: median (range) | Loaded hourly cost and source | Labor per section | Confidence |
|---|---|---|---|---|---|

Labor per section = loaded hourly cost / sections per man-hour.

The owner confirms or edits each row. Record the confirmed figures in the session notes as the owner's rule, with "from Operator actuals, [window], [n] jobs" as the source, then run the [base cost check](base-cost-check.md) with them.

## Limits to state in the receipt

- Rates come from jobs Operator recorded, with whatever clocking gaps they have. They describe how this company has built, not how fast a crew could build.
- Sold hours stand in for measured tear-out time.
- Seasonal and crew-mix changes move the rate. Rerun after a season or a crew change.
