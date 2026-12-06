# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T10:52:38.033971+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.2389` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.1977` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.7639` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0032` n `13`; crypto_alt avg `0.3085` n `240`; crypto_major avg `0.301` n `8`; equity avg `0.1022` n `169`; fx avg `0.0053` n `6`; index avg `0.0097` n `27`; metal avg `0.0102` n `21`; unknown avg `-0.3653` n `1269`
- 1h: commodity avg `-0.0073` n `13`; crypto_alt avg `0.9171` n `240`; crypto_major avg `1.0094` n `8`; equity avg `0.283` n `169`; fx avg `-0.0075` n `6`; index avg `0.0257` n `27`; metal avg `-0.0032` n `21`; unknown avg `10.128` n `1221`
- 4h: commodity avg `0.0035` n `13`; crypto_alt avg `2.0628` n `240`; crypto_major avg `2.2424` n `8`; equity avg `0.4785` n `169`; fx avg `-0.0076` n `6`; index avg `0.0345` n `27`; metal avg `0.0447` n `21`; unknown avg `10.5561` n `1161`
- 24h: commodity avg `0.0611` n `13`; crypto_alt avg `3.2565` n `240`; crypto_major avg `3.5816` n `8`; equity avg `0.8527` n `169`; fx avg `0.0596` n `6`; index avg `-0.0229` n `27`; metal avg `0.0622` n `21`; unknown avg `243.9868` n `1075`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1376`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
