# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T03:52:33.041259+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.09` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-2.0868` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-1.5292` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.4595` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0101` n `13`; crypto_alt avg `-0.1205` n `240`; crypto_major avg `-0.0749` n `8`; equity avg `-0.0877` n `169`; fx avg `0.0005` n `6`; index avg `-0.0079` n `27`; metal avg `-0.006` n `21`; unknown avg `-0.1507` n `1270`
- 1h: commodity avg `0.0781` n `13`; crypto_alt avg `1.8199` n `240`; crypto_major avg `1.3052` n `8`; equity avg `0.6187` n `169`; fx avg `0.009` n `6`; index avg `0.0551` n `27`; metal avg `0.0207` n `21`; unknown avg `0.7074` n `1254`
- 4h: commodity avg `-0.0349` n `13`; crypto_alt avg `0.6198` n `240`; crypto_major avg `-1.3915` n `8`; equity avg `0.6953` n `169`; fx avg `0.0744` n `6`; index avg `0.068` n `27`; metal avg `0.1377` n `21`; unknown avg `0.9208` n `1244`
- 24h: commodity avg `-0.7732` n `13`; crypto_alt avg `-11.95` n `240`; crypto_major avg `-12.7919` n `8`; equity avg `-2.0727` n `169`; fx avg `0.0764` n `6`; index avg `-0.2178` n `27`; metal avg `0.7149` n `21`; unknown avg `0.8802` n `1013`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1112`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1023`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0784`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
