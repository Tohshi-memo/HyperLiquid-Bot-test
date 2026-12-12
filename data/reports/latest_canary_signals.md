# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T06:22:41.785110+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0231` n `13`; crypto_alt avg `0.1177` n `240`; crypto_major avg `0.1867` n `8`; equity avg `0.0833` n `169`; fx avg `0.0` n `6`; index avg `0.0043` n `27`; metal avg `0.0112` n `21`; unknown avg `63.1402` n `1273`
- 1h: commodity avg `-0.055` n `13`; crypto_alt avg `-0.2069` n `240`; crypto_major avg `0.0983` n `8`; equity avg `0.0945` n `169`; fx avg `-0.0009` n `6`; index avg `0.0075` n `27`; metal avg `0.0275` n `21`; unknown avg `-0.0814` n `1239`
- 4h: commodity avg `-0.118` n `13`; crypto_alt avg `0.2458` n `240`; crypto_major avg `0.6372` n `8`; equity avg `0.0484` n `169`; fx avg `0.0135` n `6`; index avg `-0.0133` n `27`; metal avg `0.031` n `21`; unknown avg `0.05` n `1225`
- 24h: commodity avg `-0.9327` n `13`; crypto_alt avg `1.2603` n `240`; crypto_major avg `1.3557` n `8`; equity avg `2.2611` n `169`; fx avg `-0.0448` n `6`; index avg `0.302` n `27`; metal avg `0.6581` n `21`; unknown avg `7.1153` n `950`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1702`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1053`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0933`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
