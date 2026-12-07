# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T22:22:38.278043+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-5.4236` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-1.5215` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.3274` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0112` n `13`; crypto_alt avg `-0.2266` n `240`; crypto_major avg `-0.2383` n `8`; equity avg `0.0313` n `169`; fx avg `0.0102` n `6`; index avg `0.0082` n `27`; metal avg `-0.006` n `21`; unknown avg `0.3366` n `1272`
- 1h: commodity avg `-0.0395` n `13`; crypto_alt avg `-0.1466` n `240`; crypto_major avg `0.0094` n `8`; equity avg `0.2803` n `169`; fx avg `0.0125` n `6`; index avg `0.0181` n `27`; metal avg `0.0096` n `21`; unknown avg `0.8637` n `1242`
- 4h: commodity avg `-0.2915` n `13`; crypto_alt avg `-0.3784` n `240`; crypto_major avg `-1.3267` n `8`; equity avg `4.0969` n `169`; fx avg `0.0106` n `6`; index avg `0.0007` n `27`; metal avg `0.1948` n `21`; unknown avg `12.0111` n `1196`
- 24h: commodity avg `-0.95` n `13`; crypto_alt avg `0.7552` n `240`; crypto_major avg `-0.945` n `8`; equity avg `-0.2731` n `169`; fx avg `-0.007` n `6`; index avg `-0.2561` n `27`; metal avg `-0.2944` n `21`; unknown avg `12.1237` n `1003`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1238`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1237`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1095`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1053`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0999`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0963`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
