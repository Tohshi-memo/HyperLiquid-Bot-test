# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T01:37:26.147123+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0364` n `13`; crypto_alt avg `-0.0876` n `240`; crypto_major avg `0.0475` n `8`; equity avg `0.0169` n `169`; fx avg `0.0` n `6`; index avg `0.0063` n `27`; metal avg `-0.0006` n `21`; unknown avg `0.1026` n `1276`
- 1h: commodity avg `0.0297` n `13`; crypto_alt avg `0.029` n `240`; crypto_major avg `0.0021` n `8`; equity avg `0.0324` n `169`; fx avg `-0.0005` n `6`; index avg `0.0189` n `27`; metal avg `0.0144` n `21`; unknown avg `0.1774` n `1260`
- 4h: commodity avg `0.0195` n `13`; crypto_alt avg `0.1913` n `240`; crypto_major avg `-0.1351` n `8`; equity avg `-0.0453` n `169`; fx avg `0.0032` n `6`; index avg `0.0065` n `27`; metal avg `-0.0163` n `21`; unknown avg `1.8938` n `1234`
- 24h: commodity avg `0.0009` n `13`; crypto_alt avg `0.1235` n `240`; crypto_major avg `0.2747` n `8`; equity avg `0.1325` n `169`; fx avg `0.02` n `6`; index avg `-0.0117` n `27`; metal avg `-0.0103` n `21`; unknown avg `109.8403` n `1099`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1587`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1235`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1177`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.107`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0973`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
