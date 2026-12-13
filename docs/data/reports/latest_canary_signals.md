# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T15:52:27.322402+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0319` n `13`; crypto_alt avg `-0.0454` n `240`; crypto_major avg `-0.0672` n `8`; equity avg `-0.0279` n `169`; fx avg `-0.0015` n `6`; index avg `0.0021` n `27`; metal avg `0.0026` n `21`; unknown avg `1.2023` n `1281`
- 1h: commodity avg `-0.0089` n `13`; crypto_alt avg `-0.0459` n `240`; crypto_major avg `-0.0095` n `8`; equity avg `-0.1001` n `169`; fx avg `-0.0026` n `6`; index avg `-0.0109` n `27`; metal avg `0.0053` n `21`; unknown avg `0.2071` n `1267`
- 4h: commodity avg `0.0115` n `13`; crypto_alt avg `-0.0519` n `240`; crypto_major avg `0.2246` n `8`; equity avg `0.0674` n `169`; fx avg `0.0034` n `6`; index avg `-0.0061` n `27`; metal avg `0.0065` n `21`; unknown avg `359.5153` n `1240`
- 24h: commodity avg `0.0231` n `13`; crypto_alt avg `0.29` n `240`; crypto_major avg `0.0291` n `8`; equity avg `0.0986` n `169`; fx avg `0.0092` n `6`; index avg `0.0066` n `27`; metal avg `0.0325` n `21`; unknown avg `4.2145` n `1100`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1477`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1442`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1289`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1062`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1059`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
