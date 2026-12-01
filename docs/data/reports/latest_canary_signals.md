# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T02:07:27.731025+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0531` n `13`; crypto_alt avg `0.4083` n `239`; crypto_major avg `0.4893` n `8`; equity avg `0.4855` n `168`; fx avg `-0.0004` n `6`; index avg `0.0514` n `27`; metal avg `0.004` n `21`; unknown avg `1.5399` n `1253`
- 1h: commodity avg `-0.0032` n `13`; crypto_alt avg `0.3492` n `239`; crypto_major avg `0.2978` n `8`; equity avg `0.0895` n `168`; fx avg `0.0211` n `6`; index avg `0.0384` n `27`; metal avg `-0.1791` n `21`; unknown avg `2.7885` n `1261`
- 4h: commodity avg `-0.018` n `13`; crypto_alt avg `1.0476` n `239`; crypto_major avg `1.0727` n `8`; equity avg `0.574` n `168`; fx avg `0.0288` n `6`; index avg `0.1084` n `27`; metal avg `-0.1831` n `21`; unknown avg `0.6371` n `1217`
- 24h: commodity avg `-0.3747` n `13`; crypto_alt avg `1.9538` n `239`; crypto_major avg `1.5069` n `8`; equity avg `3.1532` n `168`; fx avg `-0.2153` n `6`; index avg `0.3366` n `27`; metal avg `-0.656` n `21`; unknown avg `148.5292` n `1057`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0984`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0707`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0579`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0546`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0503`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0475`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0406`, n `668`, weak_sample_signal
