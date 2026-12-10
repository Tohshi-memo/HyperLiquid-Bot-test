# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T10:52:33.093075+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3517` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0564` n `13`; crypto_alt avg `0.0067` n `240`; crypto_major avg `-0.0344` n `8`; equity avg `-0.0112` n `169`; fx avg `-0.0032` n `6`; index avg `-0.0006` n `27`; metal avg `0.0171` n `21`; unknown avg `0.3286` n `1274`
- 1h: commodity avg `-0.0453` n `13`; crypto_alt avg `-0.0344` n `240`; crypto_major avg `0.0169` n `8`; equity avg `0.2295` n `169`; fx avg `0.0108` n `6`; index avg `0.0217` n `27`; metal avg `0.1309` n `21`; unknown avg `0.6083` n `1258`
- 4h: commodity avg `-0.0949` n `13`; crypto_alt avg `-1.0669` n `240`; crypto_major avg `-1.3812` n `8`; equity avg `-0.1055` n `169`; fx avg `-0.0005` n `6`; index avg `-0.0295` n `27`; metal avg `-0.0522` n `21`; unknown avg `177.7537` n `1142`
- 24h: commodity avg `-0.1951` n `13`; crypto_alt avg `0.6899` n `240`; crypto_major avg `-0.2944` n `8`; equity avg `2.1099` n `169`; fx avg `-0.0044` n `6`; index avg `0.1118` n `27`; metal avg `-0.0614` n `21`; unknown avg `81.6007` n `1068`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1516`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1006`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0908`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0628`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.052`, n `668`, weak_sample_signal
