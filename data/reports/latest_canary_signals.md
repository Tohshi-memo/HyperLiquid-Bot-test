# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T19:07:31.329345+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0325` n `13`; crypto_alt avg `0.0235` n `240`; crypto_major avg `-0.1298` n `8`; equity avg `-0.1892` n `169`; fx avg `0.0033` n `6`; index avg `-0.0288` n `27`; metal avg `-0.0653` n `21`; unknown avg `0.7867` n `1265`
- 1h: commodity avg `0.1387` n `13`; crypto_alt avg `0.0007` n `240`; crypto_major avg `0.2911` n `8`; equity avg `0.5432` n `169`; fx avg `0.0193` n `6`; index avg `0.0462` n `27`; metal avg `-0.0213` n `21`; unknown avg `211.5764` n `1257`
- 4h: commodity avg `-0.0518` n `13`; crypto_alt avg `-1.5017` n `240`; crypto_major avg `-1.1466` n `8`; equity avg `-1.6286` n `169`; fx avg `-0.0385` n `6`; index avg `-0.1783` n `27`; metal avg `-0.3397` n `21`; unknown avg `217.331` n `1245`
- 24h: commodity avg `0.0906` n `13`; crypto_alt avg `-1.4837` n `240`; crypto_major avg `-1.5198` n `8`; equity avg `-1.1937` n `169`; fx avg `-0.1212` n `6`; index avg `-0.0992` n `27`; metal avg `-0.8998` n `21`; unknown avg `261.7422` n `1013`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.173`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.119`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1176`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1157`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1125`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
