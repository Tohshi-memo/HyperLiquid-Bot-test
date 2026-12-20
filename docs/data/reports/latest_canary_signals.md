# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T19:07:30.403310+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0021` n `13`; crypto_alt avg `0.4957` n `240`; crypto_major avg `0.4612` n `8`; equity avg `0.0837` n `170`; fx avg `0.0052` n `6`; index avg `-0.0003` n `27`; metal avg `0.0011` n `21`; unknown avg `0.1074` n `1269`
- 1h: commodity avg `-0.0191` n `13`; crypto_alt avg `0.3717` n `240`; crypto_major avg `0.4247` n `8`; equity avg `0.0281` n `170`; fx avg `0.0052` n `6`; index avg `-0.0037` n `27`; metal avg `0.0016` n `21`; unknown avg `-0.2367` n `1265`
- 4h: commodity avg `-0.0016` n `13`; crypto_alt avg `0.292` n `240`; crypto_major avg `1.08` n `8`; equity avg `0.2079` n `170`; fx avg `0.0041` n `6`; index avg `0.0181` n `27`; metal avg `0.0123` n `21`; unknown avg `0.0361` n `1229`
- 24h: commodity avg `0.0287` n `13`; crypto_alt avg `-0.384` n `240`; crypto_major avg `0.3932` n `8`; equity avg `-0.2673` n `170`; fx avg `0.0013` n `6`; index avg `-0.0093` n `27`; metal avg `-0.0051` n `21`; unknown avg `4.6203` n `1000`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0824`, n `669`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0746`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.074`, n `669`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0707`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0688`, n `669`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0603`, n `669`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0574`, n `669`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0559`, n `669`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.054`, n `669`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0492`, n `669`, weak_sample_signal
