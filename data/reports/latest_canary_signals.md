# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T02:52:31.896361+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0129` n `13`; crypto_alt avg `-0.148` n `240`; crypto_major avg `-0.2655` n `8`; equity avg `0.1071` n `170`; fx avg `0.0048` n `6`; index avg `0.0228` n `27`; metal avg `-0.0043` n `21`; unknown avg `0.3833` n `1289`
- 1h: commodity avg `0.0825` n `13`; crypto_alt avg `0.041` n `240`; crypto_major avg `-0.3002` n `8`; equity avg `0.4705` n `170`; fx avg `-0.0237` n `6`; index avg `0.07` n `27`; metal avg `-0.2024` n `21`; unknown avg `-0.1942` n `1267`
- 4h: commodity avg `0.1243` n `13`; crypto_alt avg `0.1879` n `240`; crypto_major avg `-0.0843` n `8`; equity avg `0.5906` n `170`; fx avg `-0.0452` n `6`; index avg `0.0554` n `27`; metal avg `0.0682` n `21`; unknown avg `133.0193` n `1217`
- 24h: commodity avg `0.0943` n `13`; crypto_alt avg `-2.0391` n `240`; crypto_major avg `-1.3332` n `8`; equity avg `0.0625` n `170`; fx avg `-0.0824` n `6`; index avg `0.0232` n `27`; metal avg `0.0607` n `21`; unknown avg `1.4561` n `986`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1137`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0693`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0666`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
