# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T05:37:27.410005+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0024` n `13`; crypto_alt avg `-0.2195` n `240`; crypto_major avg `-0.3055` n `8`; equity avg `-0.0297` n `169`; fx avg `0.0005` n `6`; index avg `-0.0049` n `27`; metal avg `-0.0017` n `21`; unknown avg `32.8191` n `1271`
- 1h: commodity avg `-0.015` n `13`; crypto_alt avg `-0.1462` n `240`; crypto_major avg `-0.4849` n `8`; equity avg `-0.0442` n `169`; fx avg `-0.0005` n `6`; index avg `-0.0134` n `27`; metal avg `0.0083` n `21`; unknown avg `19.8085` n `1257`
- 4h: commodity avg `0.041` n `13`; crypto_alt avg `-0.4006` n `240`; crypto_major avg `0.8627` n `8`; equity avg `-0.067` n `169`; fx avg `0.0167` n `6`; index avg `0.0161` n `27`; metal avg `0.0262` n `21`; unknown avg `24.4473` n `1237`
- 24h: commodity avg `0.0704` n `13`; crypto_alt avg `-0.9898` n `240`; crypto_major avg `-0.6884` n `8`; equity avg `-0.0592` n `169`; fx avg `0.0626` n `6`; index avg `-0.0769` n `27`; metal avg `-0.0239` n `21`; unknown avg `252.7494` n `1040`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1268`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0964`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0962`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0698`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
