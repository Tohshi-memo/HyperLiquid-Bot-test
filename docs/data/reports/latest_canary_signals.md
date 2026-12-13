# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T22:22:30.851239+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0507` n `13`; crypto_alt avg `-0.2328` n `240`; crypto_major avg `-0.2201` n `8`; equity avg `-0.0687` n `169`; fx avg `0.0023` n `6`; index avg `-0.0021` n `27`; metal avg `-0.0035` n `21`; unknown avg `-0.1154` n `1267`
- 1h: commodity avg `-0.064` n `13`; crypto_alt avg `-0.5362` n `240`; crypto_major avg `-0.7282` n `8`; equity avg `-0.1388` n `169`; fx avg `0.0091` n `6`; index avg `0.007` n `27`; metal avg `-0.0012` n `21`; unknown avg `140.0243` n `1237`
- 4h: commodity avg `0.0168` n `13`; crypto_alt avg `-0.577` n `240`; crypto_major avg `-0.558` n `8`; equity avg `-0.1279` n `169`; fx avg `0.0216` n `6`; index avg `0.0003` n `27`; metal avg `-0.0207` n `21`; unknown avg `0.0223` n `1193`
- 24h: commodity avg `-0.0051` n `13`; crypto_alt avg `-0.3616` n `240`; crypto_major avg `0.0567` n `8`; equity avg `0.03` n `169`; fx avg `0.0239` n `6`; index avg `0.0218` n `27`; metal avg `-0.0068` n `21`; unknown avg `1.1686` n `1070`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1487`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1449`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1342`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.1006`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
