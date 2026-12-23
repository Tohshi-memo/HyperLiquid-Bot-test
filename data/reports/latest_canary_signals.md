# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T12:52:33.114970+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0553` n `13`; crypto_alt avg `0.027` n `240`; crypto_major avg `-0.1119` n `8`; equity avg `-0.0032` n `188`; fx avg `0.009` n `6`; index avg `0.0077` n `27`; metal avg `0.0544` n `21`; unknown avg `-0.0186` n `1372`
- 1h: commodity avg `0.1502` n `13`; crypto_alt avg `0.3536` n `240`; crypto_major avg `0.2552` n `8`; equity avg `-0.0512` n `188`; fx avg `0.0052` n `6`; index avg `-0.0058` n `27`; metal avg `0.0222` n `21`; unknown avg `-0.0947` n `1344`
- 4h: commodity avg `-0.0065` n `13`; crypto_alt avg `0.2108` n `240`; crypto_major avg `-0.0946` n `8`; equity avg `0.0343` n `188`; fx avg `-0.0307` n `6`; index avg `-0.0022` n `27`; metal avg `0.0595` n `21`; unknown avg `48.275` n `1340`
- 24h: commodity avg `-0.4085` n `13`; crypto_alt avg `2.3676` n `240`; crypto_major avg `2.9762` n `8`; equity avg `0.0969` n `188`; fx avg `-0.0419` n `6`; index avg `0.1125` n `27`; metal avg `0.3291` n `21`; unknown avg `2.579` n `1120`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1579`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0768`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0605`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0588`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0582`, n `668`, weak_sample_signal
