# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T06:52:26.071280+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.7957` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.7289` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.0741` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.018` n `13`; crypto_alt avg `0.28` n `240`; crypto_major avg `0.4266` n `8`; equity avg `0.0864` n `169`; fx avg `0.001` n `6`; index avg `0.0053` n `27`; metal avg `0.0161` n `21`; unknown avg `0.0429` n `1271`
- 1h: commodity avg `0.0396` n `13`; crypto_alt avg `0.3635` n `240`; crypto_major avg `0.6379` n `8`; equity avg `0.1593` n `169`; fx avg `0.0324` n `6`; index avg `0.0119` n `27`; metal avg `0.0107` n `21`; unknown avg `0.1453` n `1237`
- 4h: commodity avg `0.0693` n `13`; crypto_alt avg `2.8538` n `240`; crypto_major avg `2.7982` n `8`; equity avg `0.7241` n `169`; fx avg `-0.0162` n `6`; index avg `0.0482` n `27`; metal avg `0.0025` n `21`; unknown avg `0.7317` n `1224`
- 24h: commodity avg `-0.7684` n `13`; crypto_alt avg `-10.7551` n `240`; crypto_major avg `-10.5898` n `8`; equity avg `-1.0385` n `169`; fx avg `0.0253` n `6`; index avg `-0.1091` n `27`; metal avg `1.1466` n `21`; unknown avg `-1.021` n `1011`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1092`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1007`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0973`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0729`, n `668`, weak_sample_signal
