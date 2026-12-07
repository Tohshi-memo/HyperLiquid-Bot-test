# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T06:52:27.093950+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `1.5331` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0573` n `13`; crypto_alt avg `0.0754` n `240`; crypto_major avg `0.0462` n `8`; equity avg `0.1555` n `169`; fx avg `0.005` n `6`; index avg `0.0171` n `27`; metal avg `-0.0305` n `21`; unknown avg `-0.2503` n `1272`
- 1h: commodity avg `0.0092` n `13`; crypto_alt avg `0.6537` n `240`; crypto_major avg `0.9456` n `8`; equity avg `0.2867` n `169`; fx avg `0.0133` n `6`; index avg `0.0369` n `27`; metal avg `0.0889` n `21`; unknown avg `-0.0778` n `1228`
- 4h: commodity avg `0.0353` n `13`; crypto_alt avg `1.0357` n `240`; crypto_major avg `1.2388` n `8`; equity avg `-0.2943` n `169`; fx avg `-0.024` n `6`; index avg `-0.0183` n `27`; metal avg `-0.0071` n `21`; unknown avg `3.2421` n `1208`
- 24h: commodity avg `0.2363` n `13`; crypto_alt avg `5.5017` n `240`; crypto_major avg `6.522` n `8`; equity avg `0.0305` n `169`; fx avg `-0.09` n `6`; index avg `0.0538` n `27`; metal avg `0.0439` n `21`; unknown avg `464.3414` n `1017`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1758`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1375`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1289`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1003`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
