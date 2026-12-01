# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T19:37:31.011163+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0387` n `13`; crypto_alt avg `-0.0637` n `240`; crypto_major avg `-0.0643` n `8`; equity avg `-0.0351` n `168`; fx avg `0.0016` n `6`; index avg `-0.0057` n `27`; metal avg `0.0036` n `21`; unknown avg `-0.0292` n `1266`
- 1h: commodity avg `-0.0399` n `13`; crypto_alt avg `-0.0475` n `240`; crypto_major avg `0.1469` n `8`; equity avg `0.3476` n `168`; fx avg `0.0048` n `6`; index avg `0.0254` n `27`; metal avg `0.0624` n `21`; unknown avg `9.4428` n `1256`
- 4h: commodity avg `-0.1406` n `13`; crypto_alt avg `0.1414` n `240`; crypto_major avg `0.1355` n `8`; equity avg `0.8483` n `168`; fx avg `0.0435` n `6`; index avg `0.0787` n `27`; metal avg `0.0012` n `21`; unknown avg `3.7898` n `1212`
- 24h: commodity avg `1.2912` n `13`; crypto_alt avg `3.6501` n `240`; crypto_major avg `3.8554` n `8`; equity avg `3.2185` n `168`; fx avg `0.093` n `6`; index avg `0.2304` n `27`; metal avg `0.0787` n `21`; unknown avg `45.9522` n `1082`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.067`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0553`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0541`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0509`, n `668`, weak_sample_signal
