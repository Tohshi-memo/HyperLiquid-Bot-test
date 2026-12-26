# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T05:07:31.942580+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.5052` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.4817` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0053` n `13`; crypto_alt avg `0.1248` n `240`; crypto_major avg `0.1073` n `8`; equity avg `0.0151` n `198`; fx avg `-0.0006` n `6`; index avg `-0.0004` n `27`; metal avg `0.0066` n `21`; unknown avg `0.1185` n `1358`
- 1h: commodity avg `0.0164` n `13`; crypto_alt avg `0.1193` n `240`; crypto_major avg `0.1627` n `8`; equity avg `0.0136` n `198`; fx avg `0.0037` n `6`; index avg `0.0007` n `27`; metal avg `0.0099` n `21`; unknown avg `-0.1546` n `1358`
- 4h: commodity avg `-0.0431` n `13`; crypto_alt avg `-0.7367` n `240`; crypto_major avg `-1.4979` n `8`; equity avg `-0.1748` n `198`; fx avg `0.0126` n `6`; index avg `-0.0162` n `27`; metal avg `0.0073` n `21`; unknown avg `2.7166` n `1336`
- 24h: commodity avg `0.1045` n `13`; crypto_alt avg `-0.4525` n `240`; crypto_major avg `-1.3643` n `8`; equity avg `-0.3781` n `198`; fx avg `0.0192` n `6`; index avg `-0.0528` n `27`; metal avg `0.0373` n `21`; unknown avg `161.7097` n `1070`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
