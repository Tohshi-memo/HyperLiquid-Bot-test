# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T21:22:37.522187+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.38` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0073` n `13`; crypto_alt avg `0.408` n `240`; crypto_major avg `0.4039` n `8`; equity avg `-0.0183` n `212`; fx avg `0.001` n `6`; index avg `-0.0064` n `27`; metal avg `0.0084` n `21`; unknown avg `0.2876` n `1500`
- 1h: commodity avg `-0.0002` n `13`; crypto_alt avg `0.2805` n `240`; crypto_major avg `0.4148` n `8`; equity avg `-0.0938` n `212`; fx avg `-0.0069` n `6`; index avg `-0.0049` n `27`; metal avg `-0.0668` n `21`; unknown avg `3.941` n `1256`
- 4h: commodity avg `0.0911` n `13`; crypto_alt avg `0.4387` n `240`; crypto_major avg `0.74` n `8`; equity avg `0.4805` n `212`; fx avg `-0.0221` n `6`; index avg `0.0324` n `27`; metal avg `-0.0384` n `21`; unknown avg `2.932` n `1240`
- 24h: commodity avg `0.884` n `13`; crypto_alt avg `0.9649` n `240`; crypto_major avg `2.2954` n `8`; equity avg `-0.8623` n `212`; fx avg `-0.124` n `6`; index avg `-0.1219` n `27`; metal avg `1.3283` n `21`; unknown avg `286.028` n `1133`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1527`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1458`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1414`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1409`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1321`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1192`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1132`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1098`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1093`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
