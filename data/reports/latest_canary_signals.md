# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T08:07:26.619172+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0668` n `13`; crypto_alt avg `0.0214` n `240`; crypto_major avg `0.1711` n `8`; equity avg `0.209` n `169`; fx avg `0.0094` n `6`; index avg `0.0326` n `27`; metal avg `-0.0559` n `21`; unknown avg `0.5423` n `1241`
- 1h: commodity avg `-0.0801` n `13`; crypto_alt avg `-0.3309` n `240`; crypto_major avg `-0.1119` n `8`; equity avg `0.1057` n `169`; fx avg `-0.023` n `6`; index avg `0.0318` n `27`; metal avg `-0.1625` n `21`; unknown avg `4.9297` n `1239`
- 4h: commodity avg `-0.1009` n `13`; crypto_alt avg `-0.0913` n `240`; crypto_major avg `0.2254` n `8`; equity avg `0.2319` n `169`; fx avg `-0.0029` n `6`; index avg `0.0138` n `27`; metal avg `-0.1327` n `21`; unknown avg `1.9329` n `1179`
- 24h: commodity avg `0.1221` n `13`; crypto_alt avg `-0.4412` n `240`; crypto_major avg `-1.1223` n `8`; equity avg `-0.5911` n `169`; fx avg `-0.0441` n `6`; index avg `-0.0023` n `27`; metal avg `-0.432` n `21`; unknown avg `859.8358` n `996`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1589`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1282`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1065`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0936`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
