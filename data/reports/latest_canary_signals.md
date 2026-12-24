# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T07:52:50.352917+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.03` n `13`; crypto_alt avg `-0.0535` n `240`; crypto_major avg `-0.0863` n `8`; equity avg `0.0816` n `196`; fx avg `0.0137` n `6`; index avg `0.0108` n `27`; metal avg `0.0238` n `21`; unknown avg `129.9305` n `1366`
- 1h: commodity avg `-0.0266` n `13`; crypto_alt avg `0.3874` n `240`; crypto_major avg `0.3711` n `8`; equity avg `0.1793` n `196`; fx avg `0.013` n `6`; index avg `0.0164` n `27`; metal avg `-0.0015` n `21`; unknown avg `134.3263` n `1342`
- 4h: commodity avg `-0.0987` n `13`; crypto_alt avg `0.7625` n `240`; crypto_major avg `1.0963` n `8`; equity avg `0.3613` n `196`; fx avg `0.019` n `6`; index avg `0.0142` n `27`; metal avg `0.2301` n `21`; unknown avg `150.0693` n `1276`
- 24h: commodity avg `-0.5085` n `13`; crypto_alt avg `1.4841` n `240`; crypto_major avg `1.4877` n `8`; equity avg `1.5979` n `196`; fx avg `-0.0003` n `6`; index avg `0.1091` n `27`; metal avg `0.7447` n `21`; unknown avg `26.4068` n `1074`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1334`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1213`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1031`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
