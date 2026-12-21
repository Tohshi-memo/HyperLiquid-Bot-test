# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T14:37:29.748598+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.047` n `13`; crypto_alt avg `-0.1119` n `240`; crypto_major avg `-0.3842` n `8`; equity avg `-0.637` n `186`; fx avg `-0.0136` n `6`; index avg `-0.0318` n `27`; metal avg `0.0298` n `21`; unknown avg `0.8974` n `1289`
- 1h: commodity avg `0.091` n `13`; crypto_alt avg `-0.152` n `240`; crypto_major avg `-0.0868` n `8`; equity avg `-0.4311` n `186`; fx avg `0.0127` n `6`; index avg `-0.0598` n `27`; metal avg `-0.0422` n `21`; unknown avg `1.1751` n `1273`
- 4h: commodity avg `0.2346` n `13`; crypto_alt avg `-0.7558` n `240`; crypto_major avg `-0.5581` n `8`; equity avg `-1.0556` n `186`; fx avg `0.0385` n `6`; index avg `-0.0955` n `27`; metal avg `-0.1574` n `21`; unknown avg `0.3508` n `1237`
- 24h: commodity avg `0.1545` n `13`; crypto_alt avg `-3.639` n `240`; crypto_major avg `-2.6692` n `8`; equity avg `0.2902` n `186`; fx avg `-0.08` n `6`; index avg `0.0348` n `27`; metal avg `-0.1842` n `21`; unknown avg `-0.723` n `859`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1236`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0715`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.062`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0569`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0567`, n `668`, weak_sample_signal
