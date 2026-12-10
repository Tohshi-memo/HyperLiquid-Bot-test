# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T02:52:26.285261+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.642` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0101` n `13`; crypto_alt avg `0.1113` n `240`; crypto_major avg `-0.0651` n `8`; equity avg `0.205` n `169`; fx avg `0.012` n `6`; index avg `0.0213` n `27`; metal avg `0.0613` n `21`; unknown avg `0.1797` n `1274`
- 1h: commodity avg `0.0775` n `13`; crypto_alt avg `0.9072` n `240`; crypto_major avg `0.4936` n `8`; equity avg `0.899` n `169`; fx avg `-0.0122` n `6`; index avg `0.1267` n `27`; metal avg `0.2248` n `21`; unknown avg `0.8169` n `1258`
- 4h: commodity avg `-0.1869` n `13`; crypto_alt avg `-0.5831` n `240`; crypto_major avg `-1.8639` n `8`; equity avg `-2.2238` n `169`; fx avg `-0.0123` n `6`; index avg `-0.2219` n `27`; metal avg `-0.6086` n `21`; unknown avg `8.6347` n `1194`
- 24h: commodity avg `-0.2787` n `13`; crypto_alt avg `1.2028` n `240`; crypto_major avg `2.8036` n `8`; equity avg `2.2911` n `169`; fx avg `0.0832` n `6`; index avg `0.1141` n `27`; metal avg `0.1834` n `21`; unknown avg `151.6838` n `1008`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1493`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1251`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
