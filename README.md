# The Ueno Bank Collapse: A Sandpile Map of Contagion Risk

An interactive network map of the collapse of ueno bank (Paraguay, November 2026), read through the Sandpile Economics framework. It maps 220 actors and 479 links, and lets you run sandpile, threshold-contagion and DebtRank simulations in the browser.

**Open the map:** https://YOUR-USERNAME.github.io/ueno-contagion-map/

*Data cutoff: 27 December 2026.*

This is a companion example to Chapter 10, "Sovereign Sandpiles: Latin America and the Architecture of Debt Crises", of the open-access book *Sandpile Economics* by Diego Vallarino.

## What the map shows

Chapter 10 looks at vulnerabilities that become synchronized across countries. The ueno case is a useful counterpoint, because the pile collapsed mostly inward:

- **Inside Paraguay:** the shock hit public and pension funds, the payment network, the currency and the sovereign premium.
- **Banking system:** the sources reviewed report no bank-to-bank contagion. Ten banks and finance companies began taking over ueno's deposits and assets on 14 December 2026.
- **Abroad:** losses stayed with ueno's own lenders and investors. The sources report no contagion to neighbouring countries' spreads.

The fragility indicators describe the ueno ecosystem (owners, related firms, public depositors and payments), not the Paraguayan banking system.

## How to use it

1. Hover over an actor for a summary, or click it to see its links, amounts, dates, evidence grade and sources.
2. Filter by actor type or link type, or keep economic links only.
3. Move the timeline to rebuild the network as of any date. Undated links stay visible unless you untick "include undated".
4. Open **Indicators**, **Sandpile** or **Contagion** to run the simulations on whatever is on screen. Select an actor first to use it as the seed.
5. Open **Data** to copy the network as JSON or CSV.

The interface is in English. Notes on actors and links are in Spanish, the language of most sources.

## Methods

| Tool | What it measures | Reference |
|---|---|---|
| Sandpile simulation | Avalanche sizes, branching ratio, tail exponent | Bak, Tang and Wiesenfeld (1987); Clauset, Shalizi and Newman (2009) |
| Threshold contagion | How far a failure spreads at a given threshold φ | Watts (2002) |
| DebtRank | Share of economic value impaired by a seed's failure | Battiston et al. (2012) |
| Epidemic threshold | Transmission rate above which a shock persists, 1/λmax | Chakrabarti et al. (2008) |
| Forman curvature | Bridges without redundancy | Sreejith et al. (2016) |

Three choices matter when reading the results:

- Economic links with no published amount take the median known amount in the simulations.
- Guaraní amounts are converted at PYG 5,850 per USD, the pre-crisis level. You can change the rate in the map.
- The sandpile is random, so its results vary slightly between runs.

## Data and evidence

The data come from public reporting: central bank and prosecutor statements, a 2024 bond prospectus, rating agencies, Moopio dossiers, and Paraguayan and international press. The full list, with links, is in the map under **Data → Sources**.

Every link carries one of four evidence grades:

- **Documented:** filings, prospectuses or official statements
- **Reported:** prosecutors or press
- **Alleged:** claimed, not established
- **Unverified:** no confirmation found

Alleged and unverified links are drawn as dashed lines.

## Please read before citing

- **Inclusion in the map does not imply wrongdoing.** Being charged is not a conviction. Legal status is as reported up to the cutoff date and may have changed since.
- Many debt figures were reported by the failed bank itself.
- The map is an analytical exercise, not a legal finding or investment advice.
- Views are the author's own, in a personal academic capacity.

To report an error, please open an issue with a link to a public source.

## Running it locally

Download `index.html` and open it in a browser. There is nothing to install, but you need an internet connection because the D3 library and the fonts load from the web.

## Related work

- Vallarino, D. (2026). *Sandpile Economics*. [arXiv:2604.13890](https://arxiv.org/abs/2604.13890)
- Vallarino, D. (2026). *Sovereign Stress Avalanches and Network Amplification in Latin America*. [arXiv:2606.12460](https://arxiv.org/abs/2606.12460)

## Suggested citation

> Vallarino, D. (2026). *The Ueno Bank Collapse: A Sandpile Map of Contagion Risk* [Interactive map]. Data cutoff 27 December 2026.

## Update log

- **27 December 2026:** charges against former social security officials, the former finance minister and members of the former president's family; central bank exclusion balance; first transfer of deposits; S&P affirmation; year-end market data.
- **20 November 2026:** previous data cutoff.

## Author

Diego Vallarino, Ph.D. · [diegovallarino.com](https://www.diegovallarino.com) · ORCID [0009-0003-9166-1874](https://orcid.org/0009-0003-9166-1874)
