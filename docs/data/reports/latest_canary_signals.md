# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T19:52:31.503776+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0097` n `13`; crypto_alt avg `0.0059` n `240`; crypto_major avg `-0.0112` n `8`; equity avg `0.0017` n `198`; fx avg `0.0` n `6`; index avg `-0.0023` n `27`; metal avg `0.0017` n `21`; unknown avg `0.2486` n `1374`
- 1h: commodity avg `0.0345` n `13`; crypto_alt avg `0.0505` n `240`; crypto_major avg `-0.0372` n `8`; equity avg `-0.0228` n `198`; fx avg `-0.0021` n `6`; index avg `-0.0022` n `27`; metal avg `-0.0019` n `21`; unknown avg `1.8388` n `1354`
- 4h: commodity avg `-0.0517` n `13`; crypto_alt avg `0.2147` n `240`; crypto_major avg `0.2598` n `8`; equity avg `0.0834` n `198`; fx avg `-0.0043` n `6`; index avg `0.0086` n `27`; metal avg `0.0044` n `21`; unknown avg `6.0008` n `1342`
- 24h: commodity avg `0.0569` n `13`; crypto_alt avg `0.7216` n `240`; crypto_major avg `1.6676` n `8`; equity avg `-0.0713` n `198`; fx avg `-0.042` n `6`; index avg `-0.0469` n `27`; metal avg `0.0906` n `21`; unknown avg `3.9447` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1115`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0704`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
