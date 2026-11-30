# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T00:31:11.883965+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0118` n `13`; crypto_alt avg `-0.1917` n `239`; crypto_major avg `-0.063` n `8`; equity avg `-0.0281` n `168`; fx avg `0.0028` n `6`; index avg `-0.004` n `27`; metal avg `-0.0462` n `21`; unknown avg `0.2605` n `1261`
- 1h: commodity avg `-0.0064` n `13`; crypto_alt avg `0.3785` n `239`; crypto_major avg `0.4949` n `8`; equity avg `0.3093` n `168`; fx avg `0.0298` n `6`; index avg `0.0327` n `27`; metal avg `-0.0776` n `21`; unknown avg `365.6603` n `1233`
- 4h: commodity avg `-0.1361` n `13`; crypto_alt avg `-0.6962` n `239`; crypto_major avg `-0.4123` n `8`; equity avg `-0.2256` n `168`; fx avg `0.0325` n `6`; index avg `0.0095` n `27`; metal avg `0.0217` n `21`; unknown avg `394.6316` n `1139`
- 24h: commodity avg `-0.348` n `13`; crypto_alt avg `0.318` n `239`; crypto_major avg `1.3541` n `8`; equity avg `1.6651` n `168`; fx avg `0.0353` n `6`; index avg `0.2017` n `27`; metal avg `0.1019` n `20`; unknown avg `187.9346` n `988`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1513`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1457`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1223`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1217`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0673`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0628`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0591`, n `668`, weak_sample_signal
