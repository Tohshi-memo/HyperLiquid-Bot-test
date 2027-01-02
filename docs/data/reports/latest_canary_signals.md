# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T02:52:34.834403+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.96` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.2058` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.1145` n `13`; crypto_alt avg `-0.3022` n `240`; crypto_major avg `-0.3385` n `8`; equity avg `0.0185` n `212`; fx avg `-0.0026` n `6`; index avg `0.0153` n `27`; metal avg `-0.055` n `21`; unknown avg `0.4448` n `1503`
- 1h: commodity avg `-0.1298` n `13`; crypto_alt avg `-0.5355` n `240`; crypto_major avg `-0.2733` n `8`; equity avg `-0.0305` n `212`; fx avg `-0.0017` n `6`; index avg `0.0139` n `27`; metal avg `-0.058` n `21`; unknown avg `36.3878` n `1473`
- 4h: commodity avg `0.4209` n `13`; crypto_alt avg `-1.9303` n `240`; crypto_major avg `-1.2804` n `8`; equity avg `-0.3919` n `212`; fx avg `-0.0136` n `6`; index avg `-0.0746` n `27`; metal avg `-0.1682` n `21`; unknown avg `3.3013` n `1443`
- 24h: commodity avg `1.153` n `13`; crypto_alt avg `-3.4843` n `240`; crypto_major avg `-3.1373` n `8`; equity avg `-1.0402` n `212`; fx avg `-0.0445` n `6`; index avg `-0.159` n `27`; metal avg `-0.2344` n `21`; unknown avg `1.8161` n `1121`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1945`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1402`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1336`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1241`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1233`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.118`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1068`, n `668`, weak_sample_signal
