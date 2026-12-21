# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T20:07:27.029734+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0247` n `13`; crypto_alt avg `0.1265` n `240`; crypto_major avg `-0.0938` n `8`; equity avg `0.0511` n `188`; fx avg `0.0031` n `6`; index avg `0.0035` n `27`; metal avg `-0.0342` n `21`; unknown avg `-0.0383` n `1262`
- 1h: commodity avg `-0.0195` n `13`; crypto_alt avg `-0.1608` n `240`; crypto_major avg `-0.0896` n `8`; equity avg `0.0562` n `188`; fx avg `0.0065` n `6`; index avg `0.0127` n `27`; metal avg `-0.0289` n `21`; unknown avg `0.3008` n `1264`
- 4h: commodity avg `0.0659` n `13`; crypto_alt avg `-0.154` n `240`; crypto_major avg `-0.7109` n `8`; equity avg `0.0262` n `188`; fx avg `-0.0306` n `6`; index avg `0.0115` n `27`; metal avg `-0.0429` n `21`; unknown avg `0.0928` n `1258`
- 24h: commodity avg `0.2018` n `13`; crypto_alt avg `-4.0106` n `240`; crypto_major avg `-3.8678` n `8`; equity avg `-0.1423` n `187`; fx avg `-0.1283` n `6`; index avg `0.0` n `27`; metal avg `-0.2617` n `21`; unknown avg `-1.3561` n `862`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1302`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0967`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
