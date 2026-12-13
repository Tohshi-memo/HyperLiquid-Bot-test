# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T23:07:30.127268+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0201` n `13`; crypto_alt avg `0.0188` n `240`; crypto_major avg `0.0421` n `8`; equity avg `-0.1505` n `169`; fx avg `-0.0014` n `6`; index avg `-0.0105` n `27`; metal avg `-0.0239` n `21`; unknown avg `-0.2344` n `1255`
- 1h: commodity avg `-0.1104` n `13`; crypto_alt avg `-0.0102` n `240`; crypto_major avg `0.26` n `8`; equity avg `-0.0865` n `169`; fx avg `0.0129` n `6`; index avg `-0.0032` n `27`; metal avg `-0.014` n `21`; unknown avg `20.5229` n `1237`
- 4h: commodity avg `-0.0453` n `13`; crypto_alt avg `-0.361` n `240`; crypto_major avg `-0.0415` n `8`; equity avg `-0.1273` n `169`; fx avg `0.029` n `6`; index avg `-0.0009` n `27`; metal avg `-0.0373` n `21`; unknown avg `-0.2713` n `1175`
- 24h: commodity avg `-0.0561` n `13`; crypto_alt avg `0.0688` n `240`; crypto_major avg `0.7276` n `8`; equity avg `0.104` n `169`; fx avg `0.0311` n `6`; index avg `0.0314` n `27`; metal avg `-0.0037` n `21`; unknown avg `1.1304` n `1048`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1493`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1447`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1352`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1124`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1018`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.1015`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0994`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0921`, n `668`, weak_sample_signal
