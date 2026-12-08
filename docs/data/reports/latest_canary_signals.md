# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T16:37:30.479409+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.0974` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.0951` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.9621` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0044` n `13`; crypto_alt avg `-0.0034` n `240`; crypto_major avg `0.0356` n `8`; equity avg `-0.0453` n `169`; fx avg `-0.008` n `6`; index avg `-0.0085` n `27`; metal avg `-0.0292` n `21`; unknown avg `0.4377` n `1274`
- 1h: commodity avg `0.0175` n `13`; crypto_alt avg `0.0255` n `240`; crypto_major avg `0.0541` n `8`; equity avg `-0.3177` n `169`; fx avg `0.0319` n `6`; index avg `-0.0309` n `27`; metal avg `0.0364` n `21`; unknown avg `0.8875` n `1242`
- 4h: commodity avg `-0.0242` n `13`; crypto_alt avg `-1.4378` n `240`; crypto_major avg `-2.1216` n `8`; equity avg `-1.9398` n `169`; fx avg `0.0866` n `6`; index avg `-0.1595` n `27`; metal avg `-0.0265` n `21`; unknown avg `0.1967` n `1244`
- 24h: commodity avg `-0.1566` n `13`; crypto_alt avg `0.7539` n `240`; crypto_major avg `-1.4751` n `8`; equity avg `3.4586` n `169`; fx avg `0.1385` n `6`; index avg `0.0626` n `27`; metal avg `-0.0464` n `21`; unknown avg `10.4771` n `1136`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1395`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1229`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0976`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0971`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0929`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
