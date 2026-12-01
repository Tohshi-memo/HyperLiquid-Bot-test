# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T11:22:29.151622+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0583` n `13`; crypto_alt avg `-0.189` n `239`; crypto_major avg `-0.1735` n `8`; equity avg `-0.0617` n `168`; fx avg `-0.0081` n `6`; index avg `-0.0044` n `27`; metal avg `0.034` n `21`; unknown avg `0.4199` n `1267`
- 1h: commodity avg `-0.0866` n `13`; crypto_alt avg `0.1469` n `239`; crypto_major avg `0.2583` n `8`; equity avg `0.672` n `168`; fx avg `-0.0133` n `6`; index avg `0.0646` n `27`; metal avg `0.1227` n `21`; unknown avg `160.0915` n `1259`
- 4h: commodity avg `-0.1476` n `13`; crypto_alt avg `0.5798` n `239`; crypto_major avg `0.9842` n `8`; equity avg `1.8941` n `168`; fx avg `0.069` n `6`; index avg `0.1635` n `27`; metal avg `0.3685` n `21`; unknown avg `167.5065` n `1239`
- 24h: commodity avg `-0.1244` n `13`; crypto_alt avg `2.5685` n `239`; crypto_major avg `2.6417` n `8`; equity avg `2.6875` n `168`; fx avg `0.0122` n `6`; index avg `0.2183` n `27`; metal avg `0.1424` n `21`; unknown avg `0.5227` n `1117`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0626`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.06`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0539`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0506`, n `668`, weak_sample_signal
