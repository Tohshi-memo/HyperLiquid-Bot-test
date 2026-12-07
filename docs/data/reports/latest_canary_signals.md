# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T12:37:22.325553+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.8153` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.532` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0178` n `13`; crypto_alt avg `-0.0639` n `240`; crypto_major avg `-0.1095` n `8`; equity avg `-0.1571` n `169`; fx avg `0.0058` n `6`; index avg `0.0001` n `27`; metal avg `-0.0053` n `21`; unknown avg `1.0253` n `1272`
- 1h: commodity avg `-0.0805` n `13`; crypto_alt avg `-0.4537` n `240`; crypto_major avg `-0.8171` n `8`; equity avg `-0.6952` n `169`; fx avg `-0.0132` n `6`; index avg `-0.0608` n `27`; metal avg `-0.1713` n `21`; unknown avg `361.3334` n `1244`
- 4h: commodity avg `-0.349` n `13`; crypto_alt avg `-1.1151` n `240`; crypto_major avg `-1.877` n `8`; equity avg `-1.1267` n `169`; fx avg `0.018` n `6`; index avg `-0.0617` n `27`; metal avg `-0.345` n `21`; unknown avg `2.7253` n `1240`
- 24h: commodity avg `-0.1752` n `13`; crypto_alt avg `0.7388` n `240`; crypto_major avg `0.4377` n `8`; equity avg `-1.6399` n `169`; fx avg `-0.0486` n `6`; index avg `-0.0542` n `27`; metal avg `-0.2669` n `21`; unknown avg `0.0668` n `1027`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1421`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
