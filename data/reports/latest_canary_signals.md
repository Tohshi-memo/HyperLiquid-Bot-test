# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T15:07:25.961961+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.9946` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.5646` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.0446` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.1635` n `13`; crypto_alt avg `-0.4448` n `240`; crypto_major avg `-0.3192` n `8`; equity avg `-0.552` n `169`; fx avg `-0.0094` n `6`; index avg `-0.0445` n `27`; metal avg `-0.1444` n `21`; unknown avg `-0.22` n `1257`
- 1h: commodity avg `-0.5053` n `13`; crypto_alt avg `-0.991` n `240`; crypto_major avg `-1.0339` n `8`; equity avg `-0.8749` n `169`; fx avg `-0.0362` n `6`; index avg `0.0107` n `27`; metal avg `-0.2109` n `21`; unknown avg `10.8762` n `1257`
- 4h: commodity avg `-0.5264` n `13`; crypto_alt avg `-1.2256` n `240`; crypto_major avg `-2.0078` n `8`; equity avg `-0.9463` n `169`; fx avg `-0.0765` n `6`; index avg `-0.0132` n `27`; metal avg `-0.4432` n `21`; unknown avg `11.8308` n `1243`
- 24h: commodity avg `-1.6705` n `13`; crypto_alt avg `-1.9042` n `240`; crypto_major avg `-3.5548` n `8`; equity avg `-3.394` n `169`; fx avg `-0.096` n `6`; index avg `-0.4064` n `27`; metal avg `-0.7205` n `21`; unknown avg `7.1847` n `996`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1377`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1226`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1111`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
