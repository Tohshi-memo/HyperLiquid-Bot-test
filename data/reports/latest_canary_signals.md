# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T01:52:28.276329+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.006` n `13`; crypto_alt avg `0.1536` n `240`; crypto_major avg `0.0562` n `8`; equity avg `0.1759` n `168`; fx avg `-0.0098` n `6`; index avg `0.0073` n `27`; metal avg `0.1175` n `21`; unknown avg `-0.1736` n `1267`
- 1h: commodity avg `-0.0337` n `13`; crypto_alt avg `0.2509` n `240`; crypto_major avg `0.299` n `8`; equity avg `0.9324` n `168`; fx avg `-0.0481` n `6`; index avg `0.0907` n `27`; metal avg `0.2019` n `21`; unknown avg `1.1553` n `1253`
- 4h: commodity avg `-0.0631` n `13`; crypto_alt avg `0.0953` n `240`; crypto_major avg `-0.1279` n `8`; equity avg `0.752` n `168`; fx avg `-0.0861` n `6`; index avg `0.0856` n `27`; metal avg `0.0259` n `21`; unknown avg `23.9916` n `1169`
- 24h: commodity avg `0.0639` n `13`; crypto_alt avg `0.1527` n `240`; crypto_major avg `-0.9921` n `8`; equity avg `0.6835` n `168`; fx avg `-0.1254` n `6`; index avg `-0.0197` n `27`; metal avg `1.1106` n `21`; unknown avg `231.9257` n `984`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0644`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0581`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0518`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0479`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0478`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0453`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0448`, n `668`, weak_sample_signal
