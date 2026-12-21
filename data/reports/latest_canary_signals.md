# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T07:52:28.990681+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.011` n `13`; crypto_alt avg `-0.0982` n `240`; crypto_major avg `-0.0736` n `8`; equity avg `-0.0219` n `170`; fx avg `-0.0091` n `6`; index avg `-0.0083` n `27`; metal avg `-0.019` n `21`; unknown avg `1.1005` n `1289`
- 1h: commodity avg `-0.0306` n `13`; crypto_alt avg `-0.1748` n `240`; crypto_major avg `0.0718` n `8`; equity avg `0.0971` n `170`; fx avg `-0.0134` n `6`; index avg `-0.0061` n `27`; metal avg `-0.0071` n `21`; unknown avg `0.894` n `1261`
- 4h: commodity avg `-0.2009` n `13`; crypto_alt avg `-0.1734` n `240`; crypto_major avg `0.4699` n `8`; equity avg `0.6225` n `170`; fx avg `-0.0501` n `6`; index avg `0.0509` n `27`; metal avg `-0.0383` n `21`; unknown avg `1.4056` n `1229`
- 24h: commodity avg `-0.1505` n `13`; crypto_alt avg `-2.3798` n `240`; crypto_major avg `-1.0723` n `8`; equity avg `1.05` n `170`; fx avg `-0.134` n `6`; index avg `0.0811` n `27`; metal avg `0.0582` n `21`; unknown avg `1.9968` n `976`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0694`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0638`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.058`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0531`, n `668`, weak_sample_signal
