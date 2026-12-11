# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T09:52:28.406592+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0305` n `13`; crypto_alt avg `0.4162` n `240`; crypto_major avg `0.4053` n `8`; equity avg `0.5336` n `169`; fx avg `0.0037` n `6`; index avg `0.0452` n `27`; metal avg `0.0918` n `21`; unknown avg `0.7184` n `1273`
- 1h: commodity avg `0.0209` n `13`; crypto_alt avg `0.6265` n `240`; crypto_major avg `0.6555` n `8`; equity avg `0.9306` n `169`; fx avg `0.0122` n `6`; index avg `0.0755` n `27`; metal avg `0.1471` n `21`; unknown avg `4.3165` n `1248`
- 4h: commodity avg `-0.1587` n `13`; crypto_alt avg `0.2505` n `240`; crypto_major avg `0.1011` n `8`; equity avg `0.7398` n `169`; fx avg `0.0482` n `6`; index avg `0.0533` n `27`; metal avg `0.5457` n `21`; unknown avg `191.9971` n `1044`
- 24h: commodity avg `-0.3877` n `13`; crypto_alt avg `-1.7049` n `240`; crypto_major avg `-2.0158` n `8`; equity avg `-3.0479` n `169`; fx avg `-0.1014` n `6`; index avg `-0.4929` n `27`; metal avg `-0.4998` n `21`; unknown avg `-0.8711` n `996`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1589`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1585`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1348`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1161`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
