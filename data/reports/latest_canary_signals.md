# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T05:52:32.926225+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0195` n `13`; crypto_alt avg `0.2949` n `240`; crypto_major avg `0.346` n `8`; equity avg `-0.0078` n `196`; fx avg `0.0006` n `6`; index avg `-0.0102` n `27`; metal avg `-0.025` n `21`; unknown avg `0.5333` n `1368`
- 1h: commodity avg `0.023` n `13`; crypto_alt avg `0.6727` n `240`; crypto_major avg `0.7716` n `8`; equity avg `0.2506` n `196`; fx avg `-0.0083` n `6`; index avg `0.0295` n `27`; metal avg `0.0515` n `21`; unknown avg `5.736` n `1338`
- 4h: commodity avg `-0.1097` n `13`; crypto_alt avg `0.4339` n `240`; crypto_major avg `1.0298` n `8`; equity avg `0.1716` n `196`; fx avg `-0.0016` n `6`; index avg `0.0006` n `27`; metal avg `0.2506` n `21`; unknown avg `3.0072` n `1312`
- 24h: commodity avg `-0.7217` n `13`; crypto_alt avg `1.7753` n `240`; crypto_major avg `2.0374` n `8`; equity avg `2.242` n `196`; fx avg `-0.0351` n `6`; index avg `0.1919` n `27`; metal avg `0.817` n `21`; unknown avg `5.5497` n `1078`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1253`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
