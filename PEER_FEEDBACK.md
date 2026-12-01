# Peer feedback and documented improvement

## Feedback received

A reviewer pointed out that the first version of the charts did not explain what
the measurements represent: the cumulative-performance figure had no x-axis
label, and neither figure stated where the data came from. Without that context,
a reader cannot tell what is being compared or over what period.

## Improvement made

- Added an x-axis label ("Date") and a y-axis label ("Cumulative net value")
  to the cumulative-performance figure.
- Added an explicit source note to both figures ("Source: Tushare Pro;
  split-adjusted closes").
- Resolved overlapping labels in the risk-return scatter plot and added
  captions on the portfolio page that interpret the risk-return positions.
- Commit message: **Improve chart labels and explain project findings**.

The change is implemented in `make_figures.py`; the two figures were regenerated
and copied into this site's `images/` folder.

## Verification

Local verification on 2026-12-01 confirmed that the two figures in this site's
`images/` folder are byte-identical to the regenerated figures in the project
repository.
