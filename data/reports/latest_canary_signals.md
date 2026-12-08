# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T07:07:37.708663+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0035` n `13`; crypto_alt avg `-0.1783` n `240`; crypto_major avg `-0.2911` n `8`; equity avg `-0.0074` n `169`; fx avg `0.0056` n `6`; index avg `0.0031` n `27`; metal avg `0.0066` n `21`; unknown avg `0.0104` n `1252`
- 1h: commodity avg `-0.0216` n `13`; crypto_alt avg `-0.0289` n `240`; crypto_major avg `-0.1439` n `8`; equity avg `0.1176` n `169`; fx avg `0.0189` n `6`; index avg `0.0063` n `27`; metal avg `0.0118` n `21`; unknown avg `-0.379` n `1250`
- 4h: commodity avg `0.0148` n `13`; crypto_alt avg `1.3622` n `240`; crypto_major avg `1.3854` n `8`; equity avg `0.6996` n `169`; fx avg `0.0744` n `6`; index avg `0.0832` n `27`; metal avg `0.019` n `21`; unknown avg `0.3546` n `1218`
- 24h: commodity avg `-1.0968` n `13`; crypto_alt avg `0.4046` n `240`; crypto_major avg `-2.5983` n `8`; equity avg `3.1729` n `169`; fx avg `0.1235` n `6`; index avg `0.0554` n `27`; metal avg `-0.063` n `21`; unknown avg `338.8202` n `1000`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1344`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
