# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T22:07:27.582262+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0109` n `13`; crypto_alt avg `-0.0912` n `240`; crypto_major avg `-0.1493` n `8`; equity avg `-0.1473` n `168`; fx avg `0.0192` n `6`; index avg `-0.0023` n `27`; metal avg `0.0162` n `21`; unknown avg `9.0697` n `1246`
- 1h: commodity avg `-0.0081` n `13`; crypto_alt avg `-0.4012` n `240`; crypto_major avg `-0.189` n `8`; equity avg `-0.4828` n `168`; fx avg `0.0132` n `6`; index avg `-0.0307` n `27`; metal avg `-0.0145` n `21`; unknown avg `7.0002` n `1248`
- 4h: commodity avg `-0.0052` n `13`; crypto_alt avg `-0.5205` n `240`; crypto_major avg `-0.0098` n `8`; equity avg `-0.3701` n `168`; fx avg `0.0294` n `6`; index avg `0.0098` n `27`; metal avg `0.0163` n `21`; unknown avg `9.3071` n `1202`
- 24h: commodity avg `1.2199` n `13`; crypto_alt avg `1.6787` n `240`; crypto_major avg `1.7324` n `8`; equity avg `2.172` n `168`; fx avg `0.1137` n `6`; index avg `0.241` n `27`; metal avg `0.0719` n `21`; unknown avg `5.0477` n `1094`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0638`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0551`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.054`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0499`, n `668`, weak_sample_signal
