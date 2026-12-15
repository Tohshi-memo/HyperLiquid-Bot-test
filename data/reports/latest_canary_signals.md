# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T05:22:26.955731+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.136` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0183` n `13`; crypto_alt avg `-0.4029` n `240`; crypto_major avg `-0.2877` n `8`; equity avg `-0.0775` n `169`; fx avg `0.0054` n `6`; index avg `0.004` n `27`; metal avg `-0.0246` n `21`; unknown avg `9.1873` n `1275`
- 1h: commodity avg `0.1966` n `13`; crypto_alt avg `-0.1344` n `240`; crypto_major avg `-0.1725` n `8`; equity avg `0.4062` n `169`; fx avg `0.0296` n `6`; index avg `0.0707` n `27`; metal avg `0.0721` n `21`; unknown avg `6.9849` n `1255`
- 4h: commodity avg `0.2064` n `13`; crypto_alt avg `-0.1073` n `240`; crypto_major avg `-1.1209` n `8`; equity avg `0.3365` n `169`; fx avg `0.114` n `6`; index avg `0.0151` n `27`; metal avg `0.3061` n `21`; unknown avg `1.3902` n `1231`
- 24h: commodity avg `-0.3213` n `13`; crypto_alt avg `-4.4391` n `240`; crypto_major avg `-4.2867` n `8`; equity avg `-1.3013` n `169`; fx avg `0.111` n `6`; index avg `-0.2013` n `27`; metal avg `-0.2803` n `21`; unknown avg `257.9678` n `969`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1584`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1411`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1285`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1215`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1184`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1174`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.107`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1015`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0991`, n `668`, weak_sample_signal
