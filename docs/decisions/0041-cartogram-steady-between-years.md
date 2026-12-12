# 0041. Population cartogram: count every unit on the grid, and fill gaps in a series, so places do not pulse

Status: Accepted (12 December 2026). The owner approved the change on review of the pull request.

## Context

The owner reported that, playing the population cartogram from 1950 to today, some areas "pulse": they appear and disappear from one year to the next. Measuring every unit's area in every year of the published files (`site/data/<scope>/cartogram-<level>.json`) found two causes.

**Units smaller than a grid cell.** The pipeline (ADR 0028) gave each grid cell the density of the unit under the cell's centre. A unit smaller than a cell often covers no centre at all, so its people never reach the grid and it stays its true, tiny size. Whether it covers a centre depends on where earlier passes of the flow happened to push it, so the answer changes from year to year. On the world map Hong Kong went from 0.1 to 11.7 square cells and back between 1973, 1974 and 1975; Singapore, Mauritius, Trinidad and Tobago, Qatar, Bahrain and Malta did the same. 25 countries grew by half or shrank by a third from one year to the next for no reason in the data; 53 NUTS 3 regions in Europe.

**Years without a figure.** A unit with no figure in a year was given the mean density, so for that year it went back to its geographic size. Norway has no Eurostat figure for 2021, Albania none for 2024 and Belgrade none for 2014–2016: northern Norway ballooned to many times its size in 2021 and shrank again in 2022.

The world, Europe and Italy files were all affected; Italy's provinces and regions are large enough on their grid that none of them jumped.

## Options considered

For small units:

- **A. Area-weighted rasterisation.** Each unit puts its density times the share of a cell it covers into every cell it touches; the sea fills what is left of each cell at the mean density. Every unit's people are on the grid, however small. This is what Gastner, Seguy and More describe; only cells along borders need an exact intersection, so it costs about three times as much as the centre rule per pass (0.2 s instead of 0.07 s for the world).
- **B. A finer grid.** Fewer units would fall between centres, but the smallest (Macau, Malta) would still, and run time grows with the square of the grid.
- **C. Start each year from the previous year's result.** Smooths wobble but does not get a missed unit's people onto the grid, and makes a year depend on the order of computation (ADR 0028 rejected this).

For missing years:

- **D. Interpolate for the shape only.** A gap takes the straight line between the nearest years with figures; a gap at either end the nearest figure. The colour and the card still say "no data".
- **E. Leave the unit out of that year's cartogram.** A hole would open in the map, which pulses just as much.

## Choice

A and D. `rasterise` in `src/popmap/cartogram/build.py` spreads each unit over the cells it covers by area share (`cell_shares`), and `fill_gaps` fills missing years in each unit's series before the flow. Every cartogram file was recomputed.

## Consequences

- No unit's size now jumps by half between consecutive years except where its population did: Kuwait in 1991 and Rwanda in 1995. A few German city districts on Europe's NUTS 3 grid still wobble by one or two cells (one or two pixels on screen).
- Small places now hold a steady share of their target size. Hong Kong stays at about half of its target every year instead of flicking between a dot and one and a half times its target; Singapore at about two fifths. Island units far from any neighbour (Malta, Bahrain, Macau on the world map) still stay dots: the sea around them is at the mean density and spreads their people away. That is the limitation ADR 0028 already records, but they now stay dots every year rather than sometimes.
- The median unit's area error on the world map rises from 3–5% to 5–6.5%, because cells on a border now take a mix of the two densities, which smooths the edges a little like extra blur. Weighted by population, the share of people living in units within 10% of their target is about the same as before: 98% of the world's, 93% of Europe's at NUTS 3 (92–93% before), 97–99% of Italy's by province.
- `popmap cartograms` takes about 7 minutes for the world, 9 for Europe and 6 for Italy on the development machine, run side by side.
- A unit's size in a year without a figure is an estimate. It is used only for the shape; nothing on the page reports it as data.
