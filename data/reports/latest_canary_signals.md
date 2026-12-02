# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T09:07:35.025196+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1075` n `13`; crypto_alt avg `-0.1151` n `240`; crypto_major avg `-0.1873` n `8`; equity avg `0.0146` n `168`; fx avg `0.0202` n `6`; index avg `0.0129` n `27`; metal avg `0.0592` n `21`; unknown avg `9.287` n `1253`
- 1h: commodity avg `-0.0804` n `13`; crypto_alt avg `-0.3884` n `240`; crypto_major avg `-0.7379` n `8`; equity avg `-0.3067` n `168`; fx avg `0.0456` n `6`; index avg `-0.0345` n `27`; metal avg `0.0495` n `21`; unknown avg `170.1718` n `1251`
- 4h: commodity avg `0.0662` n `13`; crypto_alt avg `0.1077` n `240`; crypto_major avg `-0.1814` n `8`; equity avg `-0.2418` n `168`; fx avg `0.0927` n `6`; index avg `-0.0446` n `27`; metal avg `0.1859` n `21`; unknown avg `9.468` n `1210`
- 24h: commodity avg `1.07` n `13`; crypto_alt avg `-0.9207` n `240`; crypto_major avg `-1.2645` n `8`; equity avg `0.1971` n `168`; fx avg `0.0228` n `6`; index avg `0.0332` n `27`; metal avg `-0.0737` n `21`; unknown avg `2.9464` n `1098`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0758`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0553`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0548`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0516`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0515`, n `668`, weak_sample_signal
