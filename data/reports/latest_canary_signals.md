# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T10:52:36.628939+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3025` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0406` n `13`; crypto_alt avg `-0.0966` n `240`; crypto_major avg `-0.0417` n `8`; equity avg `-0.0717` n `170`; fx avg `0.0162` n `6`; index avg `-0.0061` n `27`; metal avg `0.011` n `21`; unknown avg `0.0499` n `1291`
- 1h: commodity avg `0.1911` n `13`; crypto_alt avg `-0.3286` n `240`; crypto_major avg `-0.381` n `8`; equity avg `-0.0936` n `170`; fx avg `0.0385` n `6`; index avg `-0.0114` n `27`; metal avg `-0.0121` n `21`; unknown avg `0.0012` n `1271`
- 4h: commodity avg `0.1353` n `13`; crypto_alt avg `-1.1574` n `240`; crypto_major avg `-1.2857` n `8`; equity avg `0.1493` n `170`; fx avg `0.0296` n `6`; index avg `0.0168` n `27`; metal avg `-0.0742` n `21`; unknown avg `-0.1695` n `1045`
- 24h: commodity avg `0.0127` n `13`; crypto_alt avg `-2.8871` n `240`; crypto_major avg `-2.3275` n `8`; equity avg `1.3803` n `170`; fx avg `-0.087` n `6`; index avg `0.1164` n `27`; metal avg `-0.0089` n `21`; unknown avg `-0.0429` n `883`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0679`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.056`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0554`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0549`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0525`, n `668`, weak_sample_signal
