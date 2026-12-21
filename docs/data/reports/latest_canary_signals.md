# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T11:37:36.002633+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.5041` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0319` n `13`; crypto_alt avg `-0.2387` n `240`; crypto_major avg `-0.133` n `8`; equity avg `0.0254` n `172`; fx avg `0.0044` n `6`; index avg `0.0138` n `27`; metal avg `-0.0202` n `21`; unknown avg `0.2589` n `1299`
- 1h: commodity avg `0.1065` n `13`; crypto_alt avg `-0.3507` n `240`; crypto_major avg `-0.1001` n `8`; equity avg `-0.243` n `172`; fx avg `0.0052` n `6`; index avg `-0.0024` n `27`; metal avg `-0.0018` n `21`; unknown avg `1.0992` n `1263`
- 4h: commodity avg `0.2214` n `13`; crypto_alt avg `-1.3364` n `240`; crypto_major avg `-1.4858` n `8`; equity avg `-0.1328` n `172`; fx avg `0.0229` n `6`; index avg `0.0183` n `27`; metal avg `-0.0989` n `21`; unknown avg `1.3581` n `1035`
- 24h: commodity avg `0.0662` n `13`; crypto_alt avg `-3.0875` n `240`; crypto_major avg `-2.5665` n `8`; equity avg `1.1868` n `172`; fx avg `-0.1028` n `6`; index avg `0.1211` n `27`; metal avg `-0.0241` n `21`; unknown avg `2.3507` n `873`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1198`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0688`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0686`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0563`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0557`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0542`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.054`, n `668`, weak_sample_signal
