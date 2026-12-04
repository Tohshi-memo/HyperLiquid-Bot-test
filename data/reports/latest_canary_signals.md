# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T14:37:26.565517+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `-1.5963` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.2613` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0512` n `13`; crypto_alt avg `-0.5997` n `240`; crypto_major avg `-0.8359` n `8`; equity avg `-0.0655` n `169`; fx avg `0.0247` n `6`; index avg `0.0266` n `27`; metal avg `0.1506` n `21`; unknown avg `9.3744` n `1267`
- 1h: commodity avg `0.0286` n `13`; crypto_alt avg `-0.9905` n `240`; crypto_major avg `-1.3092` n `8`; equity avg `-0.8717` n `169`; fx avg `-0.0051` n `6`; index avg `-0.0479` n `27`; metal avg `0.2871` n `21`; unknown avg `5.6287` n `1257`
- 4h: commodity avg `-0.1784` n `13`; crypto_alt avg `-0.6275` n `240`; crypto_major avg `-0.4005` n `8`; equity avg `-0.193` n `169`; fx avg `0.0444` n `6`; index avg `0.026` n `27`; metal avg `0.7944` n `21`; unknown avg `1.0977` n `1227`
- 24h: commodity avg `-0.6408` n `13`; crypto_alt avg `-3.484` n `240`; crypto_major avg `-2.5101` n `8`; equity avg `-1.7531` n `169`; fx avg `0.0179` n `6`; index avg `-0.2036` n `27`; metal avg `-0.2123` n `21`; unknown avg `158.4475` n `1095`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1114`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0768`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
