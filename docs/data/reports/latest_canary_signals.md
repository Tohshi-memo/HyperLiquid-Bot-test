# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T18:22:34.779388+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.0847` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0283` n `13`; crypto_alt avg `-0.3273` n `240`; crypto_major avg `-0.4623` n `8`; equity avg `-0.2193` n `198`; fx avg `0.0018` n `6`; index avg `-0.0234` n `27`; metal avg `0.0179` n `21`; unknown avg `0.1585` n `1366`
- 1h: commodity avg `-0.1695` n `13`; crypto_alt avg `-0.6894` n `240`; crypto_major avg `-1.1541` n `8`; equity avg `-0.6507` n `198`; fx avg `0.0146` n `6`; index avg `-0.0694` n `27`; metal avg `-0.0138` n `21`; unknown avg `9.2603` n `1346`
- 4h: commodity avg `0.0087` n `13`; crypto_alt avg `-0.0108` n `240`; crypto_major avg `0.1051` n `8`; equity avg `-0.0239` n `198`; fx avg `0.0343` n `6`; index avg `-0.027` n `27`; metal avg `0.0057` n `21`; unknown avg `0.6234` n `1332`
- 24h: commodity avg `-0.4958` n `13`; crypto_alt avg `2.2777` n `240`; crypto_major avg `2.3719` n `8`; equity avg `1.0987` n `197`; fx avg `0.0847` n `6`; index avg `0.0514` n `27`; metal avg `0.4173` n `21`; unknown avg `25.0013` n `1073`

## Correlations

- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1399`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1344`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0703`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0699`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
