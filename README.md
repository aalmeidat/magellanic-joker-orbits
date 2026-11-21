# Magellanic Joker Orbits

Posterior orbits from [The Joker](https://github.com/adrn/thejoker) for 527 red giants in the Large and Small Magellanic Clouds,
from APOGEE DR17 radial velocities, and each Cloud's close-binary fraction from hierarchical Joker fits.

- **Interactive page:** https://aalmeidat.github.io/magellanic-joker-orbits/
- **How the stars were selected:** https://aalmeidat.github.io/magellanic-joker-orbits/#selection
- **Results by Cloud:** https://aalmeidat.github.io/magellanic-joker-orbits/#clouds
- **Every star of the fits** (probability of a close companion, velocities): https://aalmeidat.github.io/magellanic-joker-orbits/#every

271 stars form the SMC/LMC comparison sample: those that a hierarchical Joker fit of 4,809 APOGEE giants (log g 0.5–1.5,
[Fe/H] < -0.6 in three bins, both photometric and ASPCAP gravity scales) flags as likely close binaries (ln B_close > 2.3), plus two
flagged by a velocity range above 9.49 km/s. The other 100 are metal-rich giants ([Fe/H] > -0.6) flagged when each Cloud is
fitted on its own; the "Results by Cloud" view shows each Cloud's fraction against [Fe/H], log g and position. A further 156
candidates (1 < ln B_close <= 2.3) have orbits too, and the "Every star" view lists all 6,222 stars of the fits with their probability
of hosting a close companion and their velocities.
Each star shows its clean APOGEE visits, the MADGICS velocities of the same visits, Gaia DR3 astrometry (RUWE) and 256 posterior
orbit draws. They are a detection sample, not a complete census of binaries.

**Status:** preliminary results, not yet published.

**Data and software:** APOGEE DR17 (SDSS-IV; Abdurro'uf et al. 2022), MADGICS velocities (Saydjari et al. 2025), Gaia DR3,
The Joker (Price-Whelan et al. 2017), Plotly.

**Contents:** `index.html` and `data/` (the page loads Plotly from a CDN; `data/joker_data.js` lets it open straight from disk).

Andres Almeida, University of Virginia.
