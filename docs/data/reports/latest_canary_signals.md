# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T14:07:27.965801+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.12` n `13`; crypto_alt avg `-0.0544` n `240`; crypto_major avg `0.1876` n `8`; equity avg `0.1311` n `169`; fx avg `-0.0263` n `6`; index avg `0.0181` n `27`; metal avg `-0.03` n `21`; unknown avg `0.0105` n `1256`
- 1h: commodity avg `0.119` n `13`; crypto_alt avg `-0.017` n `240`; crypto_major avg `-0.037` n `8`; equity avg `-0.2266` n `169`; fx avg `-0.038` n `6`; index avg `-0.0348` n `27`; metal avg `-0.1601` n `21`; unknown avg `-0.1845` n `1262`
- 4h: commodity avg `0.4079` n `13`; crypto_alt avg `0.4507` n `240`; crypto_major avg `0.8613` n `8`; equity avg `0.2254` n `169`; fx avg `-0.057` n `6`; index avg `0.0075` n `27`; metal avg `0.1348` n `21`; unknown avg `0.3194` n `1242`
- 24h: commodity avg `0.0271` n `13`; crypto_alt avg `0.2645` n `240`; crypto_major avg `-1.3746` n `8`; equity avg `0.9431` n `169`; fx avg `-0.1176` n `6`; index avg `0.0034` n `27`; metal avg `-0.1324` n `21`; unknown avg `79.1982` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1447`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1026`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0646`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0576`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.053`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0468`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.045`, n `668`, weak_sample_signal
