# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T09:22:28.581718+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0002` n `13`; crypto_alt avg `-0.108` n `239`; crypto_major avg `-0.1083` n `8`; equity avg `-0.1026` n `168`; fx avg `0.0104` n `6`; index avg `-0.0024` n `27`; metal avg `0.0053` n `21`; unknown avg `-0.0884` n `1263`
- 1h: commodity avg `0.0071` n `13`; crypto_alt avg `-0.1137` n `239`; crypto_major avg `-0.2325` n `8`; equity avg `-0.0379` n `168`; fx avg `0.0133` n `6`; index avg `-0.0182` n `27`; metal avg `-0.005` n `21`; unknown avg `1.2091` n `1257`
- 4h: commodity avg `-0.0935` n `13`; crypto_alt avg `-0.2062` n `239`; crypto_major avg `-0.8617` n `8`; equity avg `0.1049` n `168`; fx avg `-0.0154` n `6`; index avg `0.0385` n `27`; metal avg `-0.0787` n `21`; unknown avg `1.387` n `1183`
- 24h: commodity avg `0.1397` n `13`; crypto_alt avg `1.6439` n `239`; crypto_major avg `2.3438` n `8`; equity avg `2.4975` n `168`; fx avg `-0.108` n `6`; index avg `0.3468` n `27`; metal avg `0.016` n `20`; unknown avg `194.7588` n `938`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1434`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1346`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1149`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0645`, n `668`, weak_sample_signal
