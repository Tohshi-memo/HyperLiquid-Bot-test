# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T09:07:28.795931+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1735` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0298` n `13`; crypto_alt avg `-0.039` n `239`; crypto_major avg `-0.11` n `8`; equity avg `-0.0319` n `168`; fx avg `0.0006` n `6`; index avg `-0.0203` n `27`; metal avg `0.0191` n `21`; unknown avg `1.501` n `1265`
- 1h: commodity avg `0.0098` n `13`; crypto_alt avg `-0.2361` n `239`; crypto_major avg `-0.4787` n `8`; equity avg `-0.144` n `168`; fx avg `0.0023` n `6`; index avg `-0.0396` n `27`; metal avg `-0.1026` n `21`; unknown avg `0.1741` n `1215`
- 4h: commodity avg `-0.1175` n `13`; crypto_alt avg `-0.3891` n `239`; crypto_major avg `-1.1378` n `8`; equity avg `0.0347` n `168`; fx avg `-0.0319` n `6`; index avg `0.0357` n `27`; metal avg `-0.2237` n `21`; unknown avg `0.8406` n `1183`
- 24h: commodity avg `0.1414` n `13`; crypto_alt avg `1.8447` n `239`; crypto_major avg `2.4203` n `8`; equity avg `2.5308` n `168`; fx avg `-0.1189` n `6`; index avg `0.3362` n `27`; metal avg `0.0094` n `20`; unknown avg `247.7945` n `938`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1435`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1341`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0666`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0642`, n `668`, weak_sample_signal
