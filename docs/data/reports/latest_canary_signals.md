# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T05:37:26.388949+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.0304` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.0242` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0048` n `13`; crypto_alt avg `-0.2677` n `240`; crypto_major avg `-0.3782` n `8`; equity avg `-0.1054` n `169`; fx avg `-0.0071` n `6`; index avg `-0.0114` n `27`; metal avg `0.0016` n `21`; unknown avg `1.9157` n `1270`
- 1h: commodity avg `0.0286` n `13`; crypto_alt avg `0.8207` n `240`; crypto_major avg `0.8989` n `8`; equity avg `0.0774` n `169`; fx avg `-0.0035` n `6`; index avg `0.0021` n `27`; metal avg `-0.0055` n `21`; unknown avg `10.7802` n `1254`
- 4h: commodity avg `0.0535` n `13`; crypto_alt avg `3.2494` n `240`; crypto_major avg `2.0839` n `8`; equity avg `1.0046` n `169`; fx avg `0.0006` n `6`; index avg `0.0929` n `27`; metal avg `0.0597` n `21`; unknown avg `5.7961` n `1244`
- 24h: commodity avg `-0.6955` n `13`; crypto_alt avg `-10.1015` n `240`; crypto_major avg `-10.2585` n `8`; equity avg `-0.9089` n `169`; fx avg `0.0335` n `6`; index avg `-0.1087` n `27`; metal avg `1.0451` n `21`; unknown avg `-0.906` n `1013`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.111`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0995`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0729`, n `668`, weak_sample_signal
