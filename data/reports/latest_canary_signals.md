# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T00:37:40.338506+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0553` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0557` n `13`; crypto_alt avg `-0.0492` n `240`; crypto_major avg `0.207` n `8`; equity avg `0.0734` n `169`; fx avg `0.0199` n `6`; index avg `0.0159` n `27`; metal avg `-0.0171` n `21`; unknown avg `0.3318` n `1272`
- 1h: commodity avg `-0.1667` n `13`; crypto_alt avg `-0.1887` n `240`; crypto_major avg `-0.1945` n `8`; equity avg `-0.5324` n `169`; fx avg `0.0521` n `6`; index avg `-0.0771` n `27`; metal avg `-0.1933` n `21`; unknown avg `12.6716` n `1244`
- 4h: commodity avg `-0.3317` n `13`; crypto_alt avg `-1.0659` n `240`; crypto_major avg `-1.2204` n `8`; equity avg `-1.8739` n `169`; fx avg `0.0499` n `6`; index avg `-0.1651` n `27`; metal avg `-0.3877` n `21`; unknown avg `1.2826` n `1144`
- 24h: commodity avg `-0.1402` n `13`; crypto_alt avg `-2.3243` n `240`; crypto_major avg `-4.0646` n `8`; equity avg `-5.7812` n `169`; fx avg `-0.1002` n `6`; index avg `-0.625` n `27`; metal avg `-1.5723` n `21`; unknown avg `577.4531` n `1014`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1576`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1425`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
