# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T04:52:31.731522+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0016` n `13`; crypto_alt avg `-0.0881` n `240`; crypto_major avg `-0.0588` n `8`; equity avg `-0.089` n `170`; fx avg `-0.0054` n `6`; index avg `-0.0124` n `27`; metal avg `-0.019` n `21`; unknown avg `0.2375` n `1279`
- 1h: commodity avg `-0.0366` n `13`; crypto_alt avg `-0.0068` n `240`; crypto_major avg `-0.1923` n `8`; equity avg `-0.1962` n `170`; fx avg `-0.0145` n `6`; index avg `-0.0152` n `27`; metal avg `-0.0711` n `21`; unknown avg `1.2895` n `1249`
- 4h: commodity avg `-0.0918` n `13`; crypto_alt avg `-0.6288` n `240`; crypto_major avg `-0.9757` n `8`; equity avg `-0.8655` n `170`; fx avg `0.0259` n `6`; index avg `-0.0824` n `27`; metal avg `-0.2499` n `21`; unknown avg `6.0366` n `1243`
- 24h: commodity avg `-0.1351` n `13`; crypto_alt avg `1.9274` n `240`; crypto_major avg `0.0659` n `8`; equity avg `1.6803` n `170`; fx avg `-0.0694` n `6`; index avg `0.2503` n `27`; metal avg `0.0455` n `21`; unknown avg `286.3414` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1574`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1474`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1351`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1262`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1234`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1232`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1051`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
