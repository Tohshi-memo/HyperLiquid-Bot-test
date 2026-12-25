# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T18:07:30.616961+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.024` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.1007` n `13`; crypto_alt avg `-0.0313` n `240`; crypto_major avg `-0.0119` n `8`; equity avg `0.0176` n `198`; fx avg `0.0001` n `6`; index avg `0.0001` n `27`; metal avg `-0.0153` n `21`; unknown avg `0.1543` n `1356`
- 1h: commodity avg `-0.0996` n `13`; crypto_alt avg `-0.2717` n `240`; crypto_major avg `-0.3017` n `8`; equity avg `-0.0107` n `198`; fx avg `-0.0013` n `6`; index avg `0.0026` n `27`; metal avg `-0.0206` n `21`; unknown avg `0.7043` n `1356`
- 4h: commodity avg `-0.1149` n `13`; crypto_alt avg `-0.9591` n `240`; crypto_major avg `-1.0448` n `8`; equity avg `-0.1641` n `198`; fx avg `0.0071` n `6`; index avg `-0.0208` n `27`; metal avg `0.0282` n `21`; unknown avg `20.5029` n `1346`
- 24h: commodity avg `0.0338` n `13`; crypto_alt avg `-0.7037` n `240`; crypto_major avg `-0.1397` n `8`; equity avg `-0.2762` n `198`; fx avg `-0.0512` n `6`; index avg `-0.0643` n `27`; metal avg `0.1151` n `21`; unknown avg `2.6268` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
