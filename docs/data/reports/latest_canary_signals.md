# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T16:37:31.116798+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `5.979` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `5.8672` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.2536` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.01` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0632` n `13`; crypto_alt avg `-0.1801` n `240`; crypto_major avg `-0.0159` n `8`; equity avg `0.0931` n `169`; fx avg `-0.0012` n `6`; index avg `0.0147` n `27`; metal avg `-0.0631` n `21`; unknown avg `0.6158` n `1267`
- 1h: commodity avg `0.288` n `13`; crypto_alt avg `-0.5027` n `240`; crypto_major avg `0.7204` n `8`; equity avg `1.1669` n `169`; fx avg `0.0054` n `6`; index avg `0.1111` n `27`; metal avg `-0.0249` n `21`; unknown avg `161.0447` n `1245`
- 4h: commodity avg `0.135` n `13`; crypto_alt avg `4.0589` n `240`; crypto_major avg `6.0022` n `8`; equity avg `3.7486` n `169`; fx avg `0.0028` n `6`; index avg `0.314` n `27`; metal avg `0.0232` n `21`; unknown avg `10.4353` n `1238`
- 24h: commodity avg `-0.1622` n `13`; crypto_alt avg `-2.1094` n `240`; crypto_major avg `-4.0986` n `8`; equity avg `3.4044` n `169`; fx avg `-0.1741` n `6`; index avg `0.2874` n `27`; metal avg `0.6411` n `21`; unknown avg `264.9958` n `1002`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1058`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0966`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0552`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0548`, n `668`, weak_sample_signal
