# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T12:37:31.601170+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0742` n `13`; crypto_alt avg `-0.1161` n `240`; crypto_major avg `-0.0895` n `8`; equity avg `-0.0478` n `170`; fx avg `0.0014` n `6`; index avg `-0.0125` n `27`; metal avg `0.0275` n `21`; unknown avg `-0.1167` n `1278`
- 1h: commodity avg `-0.1925` n `13`; crypto_alt avg `0.2558` n `240`; crypto_major avg `0.1561` n `8`; equity avg `0.4429` n `170`; fx avg `-0.0459` n `6`; index avg `0.024` n `27`; metal avg `0.1591` n `21`; unknown avg `-0.179` n `1248`
- 4h: commodity avg `-0.0995` n `13`; crypto_alt avg `0.6157` n `240`; crypto_major avg `0.9864` n `8`; equity avg `1.1342` n `170`; fx avg `-0.0589` n `6`; index avg `0.086` n `27`; metal avg `0.1925` n `21`; unknown avg `-0.1217` n `1246`
- 24h: commodity avg `0.776` n `13`; crypto_alt avg `3.087` n `240`; crypto_major avg `3.1767` n `8`; equity avg `4.283` n `170`; fx avg `-0.1072` n `6`; index avg `0.362` n `27`; metal avg `0.6197` n `21`; unknown avg `2.362` n `1100`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1726`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1416`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0768`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0713`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0645`, n `668`, weak_sample_signal
