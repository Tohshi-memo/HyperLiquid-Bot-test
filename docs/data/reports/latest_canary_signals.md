# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T03:07:23.265366+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.8277` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7347` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0354` n `13`; crypto_alt avg `-0.0161` n `240`; crypto_major avg `-0.0537` n `8`; equity avg `0.0848` n `170`; fx avg `0.0005` n `6`; index avg `0.0047` n `27`; metal avg `-0.0669` n `21`; unknown avg `0.4441` n `1263`
- 1h: commodity avg `0.0162` n `13`; crypto_alt avg `-0.5675` n `240`; crypto_major avg `-0.9026` n `8`; equity avg `-0.2274` n `170`; fx avg `0.0241` n `6`; index avg `-0.0048` n `27`; metal avg `-0.1401` n `21`; unknown avg `5.4591` n `1263`
- 4h: commodity avg `-0.0134` n `13`; crypto_alt avg `-0.8549` n `240`; crypto_major avg `-1.9271` n `8`; equity avg `-0.4727` n `170`; fx avg `0.0003` n `6`; index avg `-0.0994` n `27`; metal avg `-0.1924` n `21`; unknown avg `5.5728` n `1243`
- 24h: commodity avg `-0.0484` n `13`; crypto_alt avg `2.1493` n `240`; crypto_major avg `-0.1359` n `8`; equity avg `1.9739` n `170`; fx avg `-0.0664` n `6`; index avg `0.2163` n `27`; metal avg `0.1637` n `21`; unknown avg `284.7478` n `1098`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1584`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1564`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1432`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1375`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1335`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1097`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1028`, n `668`, weak_sample_signal
