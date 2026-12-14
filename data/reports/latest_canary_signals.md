# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T15:07:31.776988+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0266` n `13`; crypto_alt avg `0.3245` n `240`; crypto_major avg `0.531` n `8`; equity avg `-0.4266` n `169`; fx avg `-0.002` n `6`; index avg `-0.0083` n `27`; metal avg `-0.0423` n `21`; unknown avg `0.0673` n `1263`
- 1h: commodity avg `0.0585` n `13`; crypto_alt avg `0.1839` n `240`; crypto_major avg `0.2955` n `8`; equity avg `1.4427` n `169`; fx avg `-0.041` n `6`; index avg `0.1292` n `27`; metal avg `-0.1829` n `21`; unknown avg `0.5025` n `1265`
- 4h: commodity avg `-0.1301` n `13`; crypto_alt avg `0.057` n `240`; crypto_major avg `0.5754` n `8`; equity avg `1.0644` n `169`; fx avg `-0.0959` n `6`; index avg `0.1302` n `27`; metal avg `0.059` n `21`; unknown avg `0.3365` n `1253`
- 24h: commodity avg `0.0815` n `13`; crypto_alt avg `-0.1449` n `240`; crypto_major avg `-0.4079` n `8`; equity avg `0.3596` n `169`; fx avg `-0.0791` n `6`; index avg `0.0706` n `27`; metal avg `-0.5598` n `21`; unknown avg `1.2978` n `1017`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1626`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.115`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1124`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1046`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
