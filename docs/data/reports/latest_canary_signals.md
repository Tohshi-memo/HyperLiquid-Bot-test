# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T13:37:27.885636+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0024` n `13`; crypto_alt avg `0.4932` n `240`; crypto_major avg `0.8085` n `8`; equity avg `0.5762` n `169`; fx avg `0.0517` n `6`; index avg `0.055` n `27`; metal avg `0.4246` n `21`; unknown avg `2.0741` n `1265`
- 1h: commodity avg `-0.0331` n `13`; crypto_alt avg `-0.0754` n `240`; crypto_major avg `0.2774` n `8`; equity avg `0.4686` n `169`; fx avg `0.0368` n `6`; index avg `0.0376` n `27`; metal avg `0.4178` n `21`; unknown avg `0.7915` n `1255`
- 4h: commodity avg `-0.2534` n `13`; crypto_alt avg `0.6466` n `240`; crypto_major avg `1.6266` n `8`; equity avg `1.162` n `169`; fx avg `0.0104` n `6`; index avg `0.1227` n `27`; metal avg `0.5216` n `21`; unknown avg `1.281` n `1225`
- 24h: commodity avg `-0.7118` n `13`; crypto_alt avg `0.6518` n `240`; crypto_major avg `2.4194` n `8`; equity avg `0.5367` n `169`; fx avg `0.0219` n `6`; index avg `-0.0733` n `27`; metal avg `-0.4689` n `21`; unknown avg `154.013` n `1093`

## Correlations

- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.067`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0583`, n `668`, weak_sample_signal
