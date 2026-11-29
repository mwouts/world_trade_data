# World Trade Statistics (WITS) API in Python

[![CI](https://github.com/mwouts/world_trade_data/actions/workflows/continuous-integration.yml/badge.svg)](https://github.com/mwouts/world_trade_data/actions/workflows/continuous-integration.yml)
[![Codecov](https://codecov.io/github/mwouts/world_trade_data/coverage.svg?branch=main)](https://codecov.io/github/mwouts/world_trade_data?branch=main)
[![Pypi](https://img.shields.io/pypi/v/world_trade_data.svg)](https://pypi.org/project/world-trade-data/)
[![pyversions](https://img.shields.io/pypi/pyversions/world_trade_data.svg)](https://pypi.org/project/world-trade-data/)
[![Jupyter Notebook](https://img.shields.io/badge/Binder-Notebook-blue.svg)](
    https://mybinder.org/v2/gh/mwouts/world_trade_data/main?filepath=README.md)
[![GitHub.io](https://img.shields.io/badge/GitHub-HTML-blue.svg)](https://mwouts.github.io/world_trade_data)
<a class="github-button" href="https://github.com/mwouts/world_trade_data" data-icon="octicon-star" data-show-count="true" aria-label="Star mwouts/world_trade_data on GitHub">Star</a>

This package is an implementation of the [World Integrated Trade Solution API](https://wits.worldbank.org/witsapiintro.aspx).
Use this package to explore the [Trade and Tariff Data](https://wits.worldbank.org/) published by the [World Bank](https://www.worldbank.org/).

## Data and API terms

`world_trade_data` is an independent Python client for the World Integrated
Trade Solution (WITS) API. The MIT license covers the client software. API
access and use of retrieved data are subject to WITS terms and the applicable
provider terms, including attribution, reuse, and redistribution requirements.

[WITS terms](https://wits.worldbank.org/WITS/wits/registration/TermsAndCondtions.aspx) ·
[WITS data FAQs](https://wits.worldbank.org/faqs.html) ·
[UNCTAD TRAINS terms](https://wits.worldbank.org/data/public/UNCTAD_TermsofUseandDisclaimer.pdf)

# Quick tutorial

## Installation

Install or update the _World Trade Data_ python package with

```
pip install world_trade_data --upgrade
```

## Get the list of countries, products, indicators

See the outputs of the commands below on [GitHub](https://mwouts.github.io/world_trade_data/). Or even, open this `README.md` as a notebook and run it interactively on [Binder](https://mybinder.org/v2/gh/mwouts/world_trade_data/main?filepath=README.md)!

```python
import pandas as pd
import numpy as np
import world_trade_data as wits
pd.set_option('display.max_rows', 6)
```

```python
wits.get_countries()
```

```python
wits.get_products()
```

```python
wits.get_indicators()
```

All these methods accept a `datasource` argument, which can be any of
```python
wits.DATASOURCES
```

The nomenclature, and data availability, are accessible with `get_nomenclatures()` and `get_dataavailability()`.

## Get the Trade or Tariff data

Indicators are available with `get_indicator`. Tariff rates can be loaded with `get_tariff_reported` and `get_tariff_estimated`.

## Working with codes rather than with category names

The three functions above accept a `name_or_id` argument that defaults to `'name'`. Use `name_or_id='id'` to
get codes rather than full description for products and countries:

```python
wits.get_indicator('MPRT-TRD-VL', reporter='usa', year='2017', name_or_id='id')
```

## Request annual totals and partner shares

Pass one year as an integer or a string. For a Trade Stats range, pass a
two-element list such as `[2010, 2023]` or `["2010", "2023"]`. The API
returns the years available for that reporter, partner, indicator, and
product. Check the returned years before comparing series.

```python
world_imports = wits.get_indicator(
    "MPRT-TRD-VL", reporter="usa", partner="wld", product="Total",
    year=[2010, 2023], name_or_id="id",
)
world_imports.index.get_level_values("Year").unique()
```

`product="Total"` requests the all-merchandise value in thousands of current
U.S. dollars. To calculate Mexico's share, request the same measure with
`partner="mex"` and divide its value by the `wld` total for each common year.
WITS also publishes the percentage directly with `MPRT-PRTNR-SHR`. Use
`product="999999"` for that indicator because its product dimension is
not applicable.

```python
mexico_share = wits.get_indicator(
    "MPRT-PRTNR-SHR", reporter="usa", partner="mex", product="999999",
    year=2023, name_or_id="id",
)
mexico_share
```

For detailed tariff schedules, `get_tariff_reported` and
`get_tariff_estimated` take numeric country codes as strings. For example,
pass `reporter="840", partner="124", year="2012"` for the United States
and Canada. Keep leading zeros in country and product codes.

## Sample use case

In the below we show how to collect and plot the Import and Export data for the USA in 2017.

![](https://raw.githubusercontent.com/mwouts/world_trade_data/main/examples/usa_2017.png)

To begin with, we request the values for the corresponding import and exports. Here, we use the default value for `partner='wld'`, and the default value for `product='all'`.

```python
usa_imports_2017 = wits.get_indicator('MPRT-TRD-VL', reporter='usa', year='2017')
usa_exports_2017 = wits.get_indicator('XPRT-TRD-VL', reporter='usa', year='2017')
```

```python
usa_imports_2017
```

Now we remove the first levels of the index

```python
usa_imports_2017 = usa_imports_2017.loc['Annual'].loc['United States'].loc['World']
usa_exports_2017 = usa_exports_2017.loc['Annual'].loc['United States'].loc['World']
```

Note that one line in the table gives the value for imports on all products:

```python
usa_imports_2017.loc['All Products']
```

In order to avoid double counting, we only look at sectors:

```python
products = wits.get_products()
sectors = products.loc[(products.grouptype=='Sector') & (products.index!='Total')].productdescription.values
sectors
```

and make sure that we reproduce well the total:

```python
assert np.isclose(usa_imports_2017.loc[sectors].Value.sum(), usa_imports_2017.loc['All Products'].Value)
```

Finally we represent the data using e.g. [Plotly's Pie Charts](https://plot.ly/python/pie-charts/)

```python
import plotly.graph_objects as go
from plotly.subplots import make_subplots

imports_musd = usa_imports_2017.loc[sectors].Value / 1e3
exports_musd = usa_exports_2017.loc[sectors].Value / 1e3

fig = make_subplots(rows=1, cols=2, specs=[[{'type':'domain'}, {'type':'domain'}]])
fig.add_trace(go.Pie(labels=sectors, values=imports_musd, name="Imports"), 1, 1)
fig.add_trace(go.Pie(labels=sectors, values=exports_musd, name="Exports"), 1, 2)

fig.update_traces(hole=.4,
                  scalegroup='usa',
                  textinfo='label',
                  hovertemplate = "%{label}<br>%{value:,.0f}M$<br>%{percent}")

fig.update_layout(
    title_text="Trade Statistics, USA, 2017",
    annotations=[dict(text='Imports<br>{:.3f}T$'.format(imports_musd.sum()/1e6),
                      x=0.17, y=0.5, font_size=16, showarrow=False),
                 dict(text='Exports<br>{:.3f}T$'.format(exports_musd.sum()/1e6),
                      x=0.83, y=0.5, font_size=16, showarrow=False)])
fig.show(renderer='notebook_connected')
```

# References & Alternatives

- The official [WITS portal](https://wits.worldbank.org/) let you visualize and download trade and tariff data. And the API implemented in this package is documented [here](https://wits.worldbank.org/witsapiintro.aspx).
- The WITS data can be accessed in R with the [tradestatistics](https://tradestatistics.io/) library.
- An alternative way to access the WITS data is to use [pandasdmx](https://pandasdmx.readthedocs.io/).



# Development

Python 3.10–3.15 is tested in CI. Install the development environment with
`pixi install --locked`, then install hooks with `pixi run pre-commit install`.
Use `pixi run test`, `pixi run lint`, and `pixi run check-dist` to validate changes.
After changing dependencies, run `pixi lock` and commit `pixi.lock`.
Alternatively, run `python -m pip install -e ".[dev]"` in a virtual environment.
The lockfile hook requires Pixi on PATH.

The default tests run offline. Run `pixi run test-live` to check the live WITS
API and execute this tutorial. These integration tests require WITS availability.

# Releases

Update `world_trade_data/version.py` and `CHANGELOG.md`, then publish a GitHub
release with a matching `v`-prefixed tag (for example, `v0.1.2`). The CI workflow
checks the tag against package metadata, runs tests and hooks, builds the source
distribution and wheel, and tests the installed wheel on every supported Python.
Only then can the isolated publishing job upload those artifacts to PyPI using
Trusted Publishing and digital attestations, without an API token.

Before the first release, a maintainer must configure a PyPI Trusted Publisher
for project `world-trade-data`, owner `mwouts`, repository `world_trade_data`,
workflow `continuous-integration.yml`, and environment `pypi`. Create that GitHub
environment with required reviewers and release tag restrictions. Publication is
restricted to the upstream repository; forks still run validation.
See the [PyPI setup guide](https://docs.pypi.org/trusted-publishers/adding-a-publisher/).
