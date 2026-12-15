# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T17:52:32.209585+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0487` n `13`; crypto_alt avg `0.2036` n `240`; crypto_major avg `0.2524` n `8`; equity avg `0.0272` n `169`; fx avg `0.009` n `6`; index avg `0.0021` n `27`; metal avg `0.0179` n `21`; unknown avg `0.9198` n `1278`
- 1h: commodity avg `0.019` n `13`; crypto_alt avg `-0.4933` n `240`; crypto_major avg `0.0338` n `8`; equity avg `-0.3689` n `169`; fx avg `0.0089` n `6`; index avg `-0.0638` n `27`; metal avg `0.0637` n `21`; unknown avg `0.0038` n `1264`
- 4h: commodity avg `-0.2594` n `13`; crypto_alt avg `-1.0428` n `240`; crypto_major avg `-1.0154` n `8`; equity avg `-0.1064` n `169`; fx avg `0.0289` n `6`; index avg `-0.0984` n `27`; metal avg `0.1783` n `21`; unknown avg `29.8777` n `1252`
- 24h: commodity avg `-0.4774` n `13`; crypto_alt avg `-2.8482` n `240`; crypto_major avg `-2.5119` n `8`; equity avg `-0.5453` n `169`; fx avg `0.2539` n `6`; index avg `-0.1917` n `27`; metal avg `0.3842` n `21`; unknown avg `33.5593` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.157`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1436`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1202`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1188`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1175`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0984`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
