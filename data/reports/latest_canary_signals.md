# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T09:37:58.773830+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0382` n `13`; crypto_alt avg `0.1387` n `240`; crypto_major avg `0.2296` n `8`; equity avg `0.2156` n `170`; fx avg `-0.0128` n `6`; index avg `0.0139` n `27`; metal avg `-0.0492` n `21`; unknown avg `0.0632` n `1277`
- 1h: commodity avg `-0.0787` n `13`; crypto_alt avg `-0.1527` n `240`; crypto_major avg `0.2513` n `8`; equity avg `0.4256` n `170`; fx avg `0.0315` n `6`; index avg `0.0558` n `27`; metal avg `-0.133` n `21`; unknown avg `-0.1062` n `1241`
- 4h: commodity avg `-0.286` n `13`; crypto_alt avg `-0.3222` n `240`; crypto_major avg `0.0455` n `8`; equity avg `0.9159` n `170`; fx avg `0.0609` n `6`; index avg `0.1056` n `27`; metal avg `-0.1674` n `21`; unknown avg `0.2338` n `1147`
- 24h: commodity avg `-0.3113` n `13`; crypto_alt avg `0.892` n `240`; crypto_major avg `-0.1521` n `8`; equity avg `1.2607` n `170`; fx avg `-0.0242` n `6`; index avg `0.1974` n `27`; metal avg `-0.2859` n `21`; unknown avg `280.6082` n `1110`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1374`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1276`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1184`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1048`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1021`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0996`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
