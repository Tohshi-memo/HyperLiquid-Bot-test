# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T09:52:25.750435+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0754` n `13`; crypto_alt avg `0.1464` n `240`; crypto_major avg `0.0682` n `8`; equity avg `-0.0283` n `169`; fx avg `0.0015` n `6`; index avg `-0.003` n `27`; metal avg `-0.0416` n `21`; unknown avg `0.1279` n `1277`
- 1h: commodity avg `0.0071` n `13`; crypto_alt avg `-0.0558` n `240`; crypto_major avg `-0.4141` n `8`; equity avg `-0.0572` n `169`; fx avg `0.0365` n `6`; index avg `-0.0153` n `27`; metal avg `-0.0318` n `21`; unknown avg `41.5931` n `1239`
- 4h: commodity avg `-0.1411` n `13`; crypto_alt avg `-0.3855` n `240`; crypto_major avg `-0.6196` n `8`; equity avg `0.3816` n `169`; fx avg `0.0339` n `6`; index avg `0.0306` n `27`; metal avg `-0.2325` n `21`; unknown avg `49.632` n `1041`
- 24h: commodity avg `0.1818` n `13`; crypto_alt avg `-0.5168` n `240`; crypto_major avg `-1.469` n `8`; equity avg `-0.8335` n `169`; fx avg `0.0143` n `6`; index avg `-0.0541` n `27`; metal avg `-0.5832` n `21`; unknown avg `0.1924` n `982`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1654`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1024`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0977`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
