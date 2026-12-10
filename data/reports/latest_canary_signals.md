# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T10:37:30.051731+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0702` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0431` n `13`; crypto_alt avg `0.026` n `240`; crypto_major avg `0.0452` n `8`; equity avg `0.0937` n `169`; fx avg `0.001` n `6`; index avg `0.0156` n `27`; metal avg `0.0037` n `21`; unknown avg `0.3323` n `1274`
- 1h: commodity avg `0.0354` n `13`; crypto_alt avg `-0.1687` n `240`; crypto_major avg `0.1643` n `8`; equity avg `0.4286` n `169`; fx avg `0.012` n `6`; index avg `0.0397` n `27`; metal avg `0.1418` n `21`; unknown avg `0.8058` n `1262`
- 4h: commodity avg `-0.0425` n `13`; crypto_alt avg `-0.9368` n `240`; crypto_major avg `-1.0701` n `8`; equity avg `0.147` n `169`; fx avg `-0.0029` n `6`; index avg `0.0001` n `27`; metal avg `-0.0166` n `21`; unknown avg `194.3547` n `1144`
- 24h: commodity avg `-0.2043` n `13`; crypto_alt avg `0.6668` n `240`; crypto_major avg `-0.336` n `8`; equity avg `2.2894` n `169`; fx avg `0.0055` n `6`; index avg `0.1331` n `27`; metal avg `-0.0335` n `21`; unknown avg `81.8788` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1543`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1023`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0756`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0628`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0617`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.052`, n `668`, weak_sample_signal
