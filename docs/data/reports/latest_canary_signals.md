# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T20:07:33.674064+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0034` n `13`; crypto_alt avg `-0.1975` n `240`; crypto_major avg `-0.2192` n `8`; equity avg `-0.0381` n `170`; fx avg `0.002` n `6`; index avg `-0.0021` n `27`; metal avg `-0.0057` n `21`; unknown avg `0.3699` n `1252`
- 1h: commodity avg `-0.0078` n `13`; crypto_alt avg `-0.163` n `240`; crypto_major avg `-0.0198` n `8`; equity avg `0.0372` n `170`; fx avg `-0.0014` n `6`; index avg `0.0069` n `27`; metal avg `-0.0021` n `21`; unknown avg `4.4697` n `1254`
- 4h: commodity avg `0.0032` n `13`; crypto_alt avg `-0.9052` n `240`; crypto_major avg `-0.6223` n `8`; equity avg `-0.1341` n `170`; fx avg `0.0023` n `6`; index avg `-0.0119` n `27`; metal avg `-0.0194` n `21`; unknown avg `2.1654` n `1222`
- 24h: commodity avg `-0.0969` n `13`; crypto_alt avg `1.3282` n `240`; crypto_major avg `2.5326` n `8`; equity avg `0.8973` n `170`; fx avg `0.0283` n `6`; index avg `-0.0005` n `27`; metal avg `0.0566` n `21`; unknown avg `29.2474` n `907`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0718`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0631`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
