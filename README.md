# Canadian tax figures

Income tax and payroll figures for Canada, Ontario and Quebec, as one JSON file per year. The files cover 2025, 2026 and 2027.

These figures are unofficial. They are copied by hand from pages of the Canada Revenue Agency, the Government of Quebec, Revenu Québec and Retraite Québec. Each section lists its sources. Check a figure against its source before you rely on it. Some figures come from changes that are announced but not yet enacted, so they can still change.

The file format can change.

## Format

Each file is named `YEAR.json` and holds up to seven sections. A section that is missing has no published figures for that year in this repo. Use the section from the newest earlier file instead.

| Section | Holds |
|---|---|
| `federal` | Income tax brackets, basic personal amount, Canada employment amount, Quebec abatement |
| `ontario` | Income tax brackets, basic personal amount, surtax, tax reduction, health premium |
| `quebec` | Income tax brackets, basic personal amount, deduction for workers |
| `cpp` | Canada Pension Plan rates for employees, basic exemption, earnings ceilings |
| `qpp` | Québec Pension Plan rates for employees, basic exemption, earnings ceilings |
| `ei` | Employment Insurance rates for employees, maximum insurable earnings |
| `qpip` | Québec Parental Insurance Plan rate for employees, maximum insurable earnings |

Each section also has two keys:

- `year` is the tax year its figures are for.
- `sources` lists the pages the figures were read from.

Rates are fractions, so 5.05% is `0.0505`. Amounts are Canadian dollars. In a table such as `brackets`, `over` is the amount above which the row applies.

## Add a year

1. Copy the newest file to `YEAR.json`, with the year in place of `YEAR`.
2. In each section with published figures for that year, type the figures and set `year`.
3. Replace `sources` with the pages you read.
4. Delete each section whose figures are not published yet.

## License

[CC0 1.0](LICENSE). You can use the figures for any purpose without asking.
