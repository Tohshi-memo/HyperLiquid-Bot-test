# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T02:37:26.692048+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.96` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.1136` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.1289` n `13`; crypto_alt avg `-0.1505` n `240`; crypto_major avg `-0.096` n `8`; equity avg `-0.0705` n `212`; fx avg `-0.0023` n `6`; index avg `-0.0084` n `27`; metal avg `-0.0127` n `21`; unknown avg `-0.1424` n `1503`
- 1h: commodity avg `0.1902` n `13`; crypto_alt avg `-0.3005` n `240`; crypto_major avg `-0.0504` n `8`; equity avg `0.0075` n `212`; fx avg `0.0019` n `6`; index avg `-0.0015` n `27`; metal avg `-0.005` n `21`; unknown avg `36.5644` n `1473`
- 4h: commodity avg `0.5783` n `13`; crypto_alt avg `-2.1104` n `240`; crypto_major avg `-1.237` n `8`; equity avg `-0.6365` n `212`; fx avg `-0.016` n `6`; index avg `-0.1234` n `27`; metal avg `-0.1359` n `21`; unknown avg `4.065` n `1445`
- 24h: commodity avg `1.2723` n `13`; crypto_alt avg `-3.1018` n `240`; crypto_major avg `-2.6867` n `8`; equity avg `-1.0239` n `212`; fx avg `-0.0396` n `6`; index avg `-0.1679` n `27`; metal avg `-0.1739` n `21`; unknown avg `1.6629` n `1121`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2018`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1407`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.132`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1222`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1207`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1202`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
