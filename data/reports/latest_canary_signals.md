# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T11:52:36.674099+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2371` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0582` n `13`; crypto_alt avg `0.0264` n `240`; crypto_major avg `0.2158` n `8`; equity avg `0.0334` n `172`; fx avg `-0.011` n `6`; index avg `0.0095` n `27`; metal avg `-0.0216` n `21`; unknown avg `13.1214` n `1305`
- 1h: commodity avg `0.0075` n `13`; crypto_alt avg `-0.2301` n `240`; crypto_major avg `0.1575` n `8`; equity avg `-0.1384` n `172`; fx avg `-0.0219` n `6`; index avg `0.0133` n `27`; metal avg `-0.0344` n `21`; unknown avg `4.2539` n `1265`
- 4h: commodity avg `0.1738` n `13`; crypto_alt avg `-1.2117` n `240`; crypto_major avg `-1.2009` n `8`; equity avg `-0.0782` n `172`; fx avg `0.0211` n `6`; index avg `0.0362` n `27`; metal avg `-0.1015` n `21`; unknown avg `1.3826` n `1037`
- 24h: commodity avg `0.0042` n `13`; crypto_alt avg `-2.9777` n `240`; crypto_major avg `-2.3831` n `8`; equity avg `1.2277` n `172`; fx avg `-0.1159` n `6`; index avg `0.1299` n `27`; metal avg `-0.0472` n `21`; unknown avg `2.3167` n `875`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0693`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0683`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0658`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0559`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0539`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0537`, n `668`, weak_sample_signal
