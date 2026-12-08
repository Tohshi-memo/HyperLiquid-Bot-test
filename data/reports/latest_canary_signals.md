# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T04:52:23.111616+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0233` n `13`; crypto_alt avg `0.0099` n `240`; crypto_major avg `0.0166` n `8`; equity avg `0.0578` n `169`; fx avg `-0.0156` n `6`; index avg `0.0078` n `27`; metal avg `-0.055` n `21`; unknown avg `-0.29` n `1268`
- 1h: commodity avg `-0.0502` n `13`; crypto_alt avg `0.0779` n `240`; crypto_major avg `0.3016` n `8`; equity avg `0.142` n `169`; fx avg `-0.0041` n `6`; index avg `0.0254` n `27`; metal avg `-0.1098` n `21`; unknown avg `0.1128` n `1238`
- 4h: commodity avg `0.0042` n `13`; crypto_alt avg `1.0256` n `240`; crypto_major avg `0.7761` n `8`; equity avg `1.4635` n `169`; fx avg `0.0737` n `6`; index avg `0.1337` n `27`; metal avg `0.1416` n `21`; unknown avg `-0.1697` n `1238`
- 24h: commodity avg `-1.1813` n `13`; crypto_alt avg `0.2476` n `240`; crypto_major avg `-2.0699` n `8`; equity avg `2.6452` n `169`; fx avg `0.0741` n `6`; index avg `-0.0094` n `27`; metal avg `-0.1387` n `21`; unknown avg `178.7826` n `998`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1408`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1263`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1225`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0892`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
