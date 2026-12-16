# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T20:22:23.803973+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0072` n `13`; crypto_alt avg `-0.1244` n `240`; crypto_major avg `-0.0322` n `8`; equity avg `0.1415` n `170`; fx avg `-0.0049` n `6`; index avg `0.0245` n `27`; metal avg `-0.01` n `21`; unknown avg `0.0462` n `1278`
- 1h: commodity avg `0.0557` n `13`; crypto_alt avg `-0.1254` n `240`; crypto_major avg `0.1885` n `8`; equity avg `0.5009` n `170`; fx avg `-0.001` n `6`; index avg `0.043` n `27`; metal avg `0.0544` n `21`; unknown avg `1.9014` n `1252`
- 4h: commodity avg `0.1432` n `13`; crypto_alt avg `0.8167` n `240`; crypto_major avg `1.5659` n `8`; equity avg `2.4136` n `170`; fx avg `-0.007` n `6`; index avg `0.2819` n `27`; metal avg `0.3313` n `21`; unknown avg `6.4496` n `1254`
- 24h: commodity avg `0.8387` n `13`; crypto_alt avg `-1.27` n `240`; crypto_major avg `-2.8253` n `8`; equity avg `2.854` n `170`; fx avg `-0.0546` n `6`; index avg `0.278` n `27`; metal avg `-0.4401` n `21`; unknown avg `2.4472` n `1147`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.2397`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.2164`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.2065`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.2014`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.189`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1717`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.166`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1638`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1222`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1196`, n `668`, weak_sample_signal
