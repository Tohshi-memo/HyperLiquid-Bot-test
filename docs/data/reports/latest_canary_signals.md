# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T22:52:27.726361+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.65` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0053` n `13`; crypto_alt avg `0.0644` n `240`; crypto_major avg `0.0235` n `8`; equity avg `-0.0729` n `169`; fx avg `-0.0035` n `6`; index avg `-0.0064` n `27`; metal avg `-0.0028` n `21`; unknown avg `0.4889` n `1274`
- 1h: commodity avg `-0.0012` n `13`; crypto_alt avg `-0.0632` n `240`; crypto_major avg `0.055` n `8`; equity avg `-0.0043` n `169`; fx avg `-0.0138` n `6`; index avg `0.0017` n `27`; metal avg `0.0061` n `21`; unknown avg `2.6871` n `1254`
- 4h: commodity avg `0.0223` n `13`; crypto_alt avg `-0.5316` n `240`; crypto_major avg `-0.5034` n `8`; equity avg `0.0208` n `169`; fx avg `-0.0123` n `6`; index avg `0.008` n `27`; metal avg `-0.0127` n `21`; unknown avg `2.0038` n `1199`
- 24h: commodity avg `0.2829` n `13`; crypto_alt avg `0.5109` n `240`; crypto_major avg `-0.1736` n `8`; equity avg `0.3615` n `169`; fx avg `0.1225` n `6`; index avg `0.1237` n `27`; metal avg `-0.2491` n `21`; unknown avg `3.4593` n `1128`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.14`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1286`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1018`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
