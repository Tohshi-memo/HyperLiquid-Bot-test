# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T03:07:30.056414+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.74` - Polymarket crypto volume is unusually high.
- 1h_index_leads_crypto: score `1.0165` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0181` n `13`; crypto_alt avg `-0.1111` n `240`; crypto_major avg `-0.209` n `8`; equity avg `-0.1276` n `169`; fx avg `-0.001` n `6`; index avg `-0.0068` n `27`; metal avg `0.1559` n `21`; unknown avg `-0.2105` n `1258`
- 1h: commodity avg `-0.1305` n `13`; crypto_alt avg `-0.7572` n `240`; crypto_major avg `-1.0908` n `8`; equity avg `-0.8695` n `169`; fx avg `-0.0019` n `6`; index avg `-0.0743` n `27`; metal avg `0.1349` n `21`; unknown avg `0.5252` n `1260`
- 4h: commodity avg `-0.1124` n `13`; crypto_alt avg `-1.0667` n `240`; crypto_major avg `-1.0134` n `8`; equity avg `-0.94` n `169`; fx avg `0.019` n `6`; index avg `-0.0668` n `27`; metal avg `0.0973` n `21`; unknown avg `3.8392` n `1244`
- 24h: commodity avg `0.1294` n `13`; crypto_alt avg `-0.436` n `240`; crypto_major avg `0.1075` n `8`; equity avg `-1.6805` n `169`; fx avg `0.1045` n `6`; index avg `-0.0669` n `27`; metal avg `-0.3018` n `21`; unknown avg `0.9271` n `1078`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1539`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1241`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1156`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1005`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0924`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
