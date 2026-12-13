# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T01:07:26.107880+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0029` n `13`; crypto_alt avg `0.0371` n `240`; crypto_major avg `0.0025` n `8`; equity avg `-0.0303` n `169`; fx avg `-0.0019` n `6`; index avg `-0.0032` n `27`; metal avg `-0.001` n `21`; unknown avg `-0.1001` n `1262`
- 1h: commodity avg `-0.0047` n `13`; crypto_alt avg `0.7572` n `240`; crypto_major avg `0.3919` n `8`; equity avg `0.0629` n `169`; fx avg `-0.0045` n `6`; index avg `0.0045` n `27`; metal avg `0.0163` n `21`; unknown avg `1.727` n `1256`
- 4h: commodity avg `-0.0164` n `13`; crypto_alt avg `0.3902` n `240`; crypto_major avg `-0.0012` n `8`; equity avg `-0.0861` n `169`; fx avg `0.0013` n `6`; index avg `-0.0146` n `27`; metal avg `-0.0218` n `21`; unknown avg `0.7226` n `1236`
- 24h: commodity avg `-0.0331` n `13`; crypto_alt avg `0.1304` n `240`; crypto_major avg `0.2734` n `8`; equity avg `0.0822` n `169`; fx avg `0.0134` n `6`; index avg `-0.035` n `27`; metal avg `-0.0346` n `21`; unknown avg `109.4858` n `1101`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1595`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1288`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1052`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
