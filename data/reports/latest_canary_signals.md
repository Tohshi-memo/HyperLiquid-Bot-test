# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T12:52:22.754042+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0718` n `13`; crypto_alt avg `-0.0154` n `240`; crypto_major avg `0.0068` n `8`; equity avg `0.009` n `170`; fx avg `-0.0488` n `6`; index avg `-0.0022` n `27`; metal avg `0.0182` n `21`; unknown avg `0.0706` n `1278`
- 1h: commodity avg `-0.1499` n `13`; crypto_alt avg `-0.0143` n `240`; crypto_major avg `-0.009` n `8`; equity avg `0.1819` n `170`; fx avg `-0.1188` n `6`; index avg `0.0064` n `27`; metal avg `0.1241` n `21`; unknown avg `-0.0451` n `1250`
- 4h: commodity avg `0.0061` n `13`; crypto_alt avg `0.578` n `240`; crypto_major avg `1.0776` n `8`; equity avg `1.0196` n `170`; fx avg `-0.0998` n `6`; index avg `0.0686` n `27`; metal avg `0.1335` n `21`; unknown avg `0.0112` n `1248`
- 24h: commodity avg `0.7984` n `13`; crypto_alt avg `3.1654` n `240`; crypto_major avg `3.3924` n `8`; equity avg `4.2593` n `170`; fx avg `-0.1565` n `6`; index avg `0.3571` n `27`; metal avg `0.6187` n `21`; unknown avg `2.2426` n `1100`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.144`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
