# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T04:52:39.627330+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0112` n `13`; crypto_alt avg `0.1135` n `240`; crypto_major avg `-0.1656` n `8`; equity avg `-0.0679` n `169`; fx avg `0.0159` n `6`; index avg `-0.0116` n `27`; metal avg `0.0221` n `21`; unknown avg `-0.2569` n `1273`
- 1h: commodity avg `0.14` n `13`; crypto_alt avg `-0.0263` n `240`; crypto_major avg `-0.5516` n `8`; equity avg `-0.2228` n `169`; fx avg `0.0261` n `6`; index avg `-0.0524` n `27`; metal avg `0.0661` n `21`; unknown avg `1.2412` n `1241`
- 4h: commodity avg `0.096` n `13`; crypto_alt avg `0.0685` n `240`; crypto_major avg `-1.0178` n `8`; equity avg `-0.4907` n `169`; fx avg `0.118` n `6`; index avg `-0.1098` n `27`; metal avg `0.1857` n `21`; unknown avg `1.3943` n `1235`
- 24h: commodity avg `-0.3722` n `13`; crypto_alt avg `-4.2416` n `240`; crypto_major avg `-4.2816` n `8`; equity avg `-1.864` n `169`; fx avg `0.0588` n `6`; index avg `-0.2871` n `27`; metal avg `-0.283` n `21`; unknown avg `256.7865` n `975`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1608`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1432`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1207`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1108`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1058`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1026`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1007`, n `668`, weak_sample_signal
