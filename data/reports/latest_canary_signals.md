# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T09:52:30.825459+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0087` n `13`; crypto_alt avg `-0.0916` n `240`; crypto_major avg `-0.2067` n `8`; equity avg `-0.2388` n `169`; fx avg `0.0006` n `6`; index avg `-0.0193` n `27`; metal avg `-0.0327` n `21`; unknown avg `0.1615` n `1272`
- 1h: commodity avg `-0.0197` n `13`; crypto_alt avg `0.1179` n `240`; crypto_major avg `-0.132` n `8`; equity avg `-0.1269` n `169`; fx avg `-0.0003` n `6`; index avg `0.0059` n `27`; metal avg `0.05` n `21`; unknown avg `0.1473` n `1258`
- 4h: commodity avg `0.2282` n `13`; crypto_alt avg `0.7237` n `240`; crypto_major avg `-0.1459` n `8`; equity avg `-0.1204` n `169`; fx avg `-0.0029` n `6`; index avg `0.0073` n `27`; metal avg `-0.1025` n `21`; unknown avg `0.2085` n `1188`
- 24h: commodity avg `-0.6902` n `13`; crypto_alt avg `0.8195` n `240`; crypto_major avg `-2.6489` n `8`; equity avg `2.5401` n `169`; fx avg `0.1024` n `6`; index avg `0.0021` n `27`; metal avg `-0.1725` n `21`; unknown avg `11.1155` n `1132`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1219`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1066`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1024`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0992`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0973`, n `668`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
