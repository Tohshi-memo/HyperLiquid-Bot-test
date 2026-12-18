# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T08:07:26.141845+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0612` n `13`; crypto_alt avg `0.0182` n `240`; crypto_major avg `-0.0756` n `8`; equity avg `0.2141` n `170`; fx avg `0.0164` n `6`; index avg `0.0182` n `27`; metal avg `0.0702` n `21`; unknown avg `0.0327` n `1187`
- 1h: commodity avg `-0.0631` n `13`; crypto_alt avg `-0.0096` n `240`; crypto_major avg `-0.209` n `8`; equity avg `0.3055` n `170`; fx avg `-0.013` n `6`; index avg `0.0404` n `27`; metal avg `0.0309` n `21`; unknown avg `-0.0642` n `1161`
- 4h: commodity avg `-0.1561` n `13`; crypto_alt avg `-0.0216` n `240`; crypto_major avg `-0.0826` n `8`; equity avg `0.1097` n `170`; fx avg `0.0036` n `6`; index avg `0.021` n `27`; metal avg `0.0249` n `21`; unknown avg `0.0174` n `1143`
- 24h: commodity avg `-0.1267` n `13`; crypto_alt avg `1.6412` n `240`; crypto_major avg `-0.0976` n `8`; equity avg `1.6431` n `170`; fx avg `-0.0357` n `6`; index avg `0.237` n `27`; metal avg `0.0544` n `21`; unknown avg `-0.286` n `1078`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.138`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1341`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1245`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1233`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1217`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1213`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
