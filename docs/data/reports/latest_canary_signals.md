# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T10:22:53.556586+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2483` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0159` n `13`; crypto_alt avg `-0.0887` n `240`; crypto_major avg `-0.1787` n `8`; equity avg `0.0395` n `170`; fx avg `0.0191` n `6`; index avg `0.0127` n `27`; metal avg `-0.0116` n `21`; unknown avg `0.015` n `1289`
- 1h: commodity avg `-0.0122` n `13`; crypto_alt avg `-0.3118` n `240`; crypto_major avg `-0.2211` n `8`; equity avg `0.1219` n `170`; fx avg `0.0162` n `6`; index avg `0.0167` n `27`; metal avg `0.0377` n `21`; unknown avg `-0.3032` n `1273`
- 4h: commodity avg `-0.1393` n `13`; crypto_alt avg `-1.2144` n `240`; crypto_major avg `-1.2263` n `8`; equity avg `0.2521` n `170`; fx avg `0.0134` n `6`; index avg `0.022` n `27`; metal avg `-0.1345` n `21`; unknown avg `-0.4512` n `1043`
- 24h: commodity avg `-0.192` n `13`; crypto_alt avg `-2.7684` n `240`; crypto_major avg `-2.2065` n `8`; equity avg `1.5082` n `170`; fx avg `-0.0913` n `6`; index avg `0.1295` n `27`; metal avg `-0.0294` n `21`; unknown avg `0.9671` n `883`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1174`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0677`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0635`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0555`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.055`, n `668`, weak_sample_signal
