# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T16:22:40.792230+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.67` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.0278` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.2507` n `13`; crypto_alt avg `-0.1831` n `240`; crypto_major avg `-0.4798` n `8`; equity avg `-0.0823` n `212`; fx avg `0.0032` n `6`; index avg `-0.0044` n `27`; metal avg `-0.0439` n `21`; unknown avg `6.8826` n `1556`
- 1h: commodity avg `-0.331` n `13`; crypto_alt avg `0.2352` n `240`; crypto_major avg `0.2797` n `8`; equity avg `0.0691` n `212`; fx avg `0.0127` n `6`; index avg `0.01` n `27`; metal avg `-0.0013` n `21`; unknown avg `10.4816` n `1514`
- 4h: commodity avg `-0.0717` n `13`; crypto_alt avg `-0.6121` n `240`; crypto_major avg `-1.0762` n `8`; equity avg `-0.3894` n `212`; fx avg `-0.0229` n `6`; index avg `-0.0484` n `27`; metal avg `-0.0857` n `21`; unknown avg `5.14` n `1510`
- 24h: commodity avg `2.8269` n `13`; crypto_alt avg `-5.6143` n `240`; crypto_major avg `-5.0715` n `8`; equity avg `-2.5171` n `212`; fx avg `-0.0564` n `6`; index avg `-0.3373` n `27`; metal avg `-0.2805` n `21`; unknown avg `2.7625` n `1053`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3145`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1994`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.193`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1856`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1707`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1499`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1456`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1213`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1036`, n `668`, weak_sample_signal
