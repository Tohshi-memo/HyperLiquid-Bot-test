# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T07:52:27.943146+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0253` n `13`; crypto_alt avg `-0.2344` n `240`; crypto_major avg `-0.3027` n `8`; equity avg `-0.1099` n `169`; fx avg `-0.0207` n `6`; index avg `-0.0064` n `27`; metal avg `-0.0472` n `21`; unknown avg `11.3491` n `1277`
- 1h: commodity avg `-0.0687` n `13`; crypto_alt avg `-0.2891` n `240`; crypto_major avg `-0.2995` n `8`; equity avg `0.0417` n `169`; fx avg `-0.0236` n `6`; index avg `0.0141` n `27`; metal avg `-0.0641` n `21`; unknown avg `5.5079` n `1265`
- 4h: commodity avg `-0.0261` n `13`; crypto_alt avg `-0.0864` n `240`; crypto_major avg `0.0038` n `8`; equity avg `0.0571` n `169`; fx avg `-0.0038` n `6`; index avg `-0.0132` n `27`; metal avg `-0.0758` n `21`; unknown avg `3.7392` n `1205`
- 24h: commodity avg `0.1896` n `13`; crypto_alt avg `-0.4906` n `240`; crypto_major avg `-1.3554` n `8`; equity avg `-0.7926` n `169`; fx avg `-0.0522` n `6`; index avg `-0.0336` n `27`; metal avg `-0.3765` n `21`; unknown avg `837.8268` n `1022`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1575`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1286`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
