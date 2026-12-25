# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T21:07:29.756480+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0094` n `13`; crypto_alt avg `0.0767` n `240`; crypto_major avg `0.0239` n `8`; equity avg `0.0156` n `198`; fx avg `-0.0009` n `6`; index avg `-0.0037` n `27`; metal avg `-0.0005` n `21`; unknown avg `2.0646` n `1212`
- 1h: commodity avg `-0.0034` n `13`; crypto_alt avg `-0.0042` n `240`; crypto_major avg `-0.0145` n `8`; equity avg `0.025` n `198`; fx avg `-0.0016` n `6`; index avg `0.0067` n `27`; metal avg `-0.0006` n `21`; unknown avg `10.0052` n `1208`
- 4h: commodity avg `-0.0366` n `13`; crypto_alt avg `0.0737` n `240`; crypto_major avg `-0.0171` n `8`; equity avg `-0.0056` n `198`; fx avg `-0.0089` n `6`; index avg `0.0097` n `27`; metal avg `-0.0093` n `21`; unknown avg `11.3021` n `1196`
- 24h: commodity avg `0.1153` n `13`; crypto_alt avg `0.507` n `240`; crypto_major avg `1.2522` n `8`; equity avg `-0.1075` n `198`; fx avg `-0.0388` n `6`; index avg `-0.0399` n `27`; metal avg `0.0992` n `21`; unknown avg `157.8526` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1122`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
