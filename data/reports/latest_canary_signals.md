# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T16:52:36.317579+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0144` n `13`; crypto_alt avg `0.3711` n `240`; crypto_major avg `0.3646` n `8`; equity avg `0.1339` n `170`; fx avg `0.0089` n `6`; index avg `0.0278` n `27`; metal avg `0.005` n `21`; unknown avg `-0.0471` n `1280`
- 1h: commodity avg `0.158` n `13`; crypto_alt avg `0.861` n `240`; crypto_major avg `0.6545` n `8`; equity avg `0.5461` n `170`; fx avg `0.0508` n `6`; index avg `0.075` n `27`; metal avg `-0.0388` n `21`; unknown avg `-0.4938` n `1248`
- 4h: commodity avg `-0.01` n `13`; crypto_alt avg `1.4411` n `240`; crypto_major avg `0.9955` n `8`; equity avg `1.8643` n `170`; fx avg `0.0452` n `6`; index avg `0.2294` n `27`; metal avg `-0.0801` n `21`; unknown avg `-0.4178` n `1246`
- 24h: commodity avg `0.5423` n `13`; crypto_alt avg `6.2665` n `240`; crypto_major avg `6.8784` n `8`; equity avg `6.7035` n `170`; fx avg `-0.119` n `6`; index avg `0.6227` n `27`; metal avg `0.847` n `21`; unknown avg `8.5919` n `1100`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1779`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.168`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1566`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1456`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0652`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0599`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.057`, n `668`, weak_sample_signal
