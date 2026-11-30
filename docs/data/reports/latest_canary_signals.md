# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T15:37:34.134151+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1643` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0278` n `13`; crypto_alt avg `-0.2121` n `239`; crypto_major avg `-0.2736` n `8`; equity avg `-0.1807` n `168`; fx avg `-0.0187` n `6`; index avg `-0.02` n `27`; metal avg `-0.0354` n `21`; unknown avg `0.1423` n `1265`
- 1h: commodity avg `0.0341` n `13`; crypto_alt avg `-0.6346` n `239`; crypto_major avg `-0.6406` n `8`; equity avg `-0.3376` n `168`; fx avg `-0.0298` n `6`; index avg `-0.0186` n `27`; metal avg `0.0459` n `21`; unknown avg `4.0803` n `1261`
- 4h: commodity avg `0.0136` n `13`; crypto_alt avg `-1.1132` n `239`; crypto_major avg `-1.1664` n `8`; equity avg `0.1688` n `168`; fx avg `-0.1065` n `6`; index avg `-0.0021` n `27`; metal avg `-0.2751` n `21`; unknown avg `46.3874` n `1247`
- 24h: commodity avg `0.1485` n `13`; crypto_alt avg `-0.9971` n `239`; crypto_major avg `-1.2149` n `8`; equity avg `1.43` n `168`; fx avg `-0.2585` n `6`; index avg `0.2187` n `27`; metal avg `-0.3876` n `20`; unknown avg `11.3824` n `1023`

## Correlations

- risk_on_score -> commodity_forward_1h_return_pct: corr `0.1238`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1231`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1108`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1005`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
