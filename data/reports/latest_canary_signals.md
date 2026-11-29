# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T21:07:28.022591+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0108` n `13`; crypto_alt avg `-0.3115` n `239`; crypto_major avg `-0.4246` n `8`; equity avg `-0.3406` n `168`; fx avg `0.0055` n `6`; index avg `-0.0259` n `27`; metal avg `-0.0308` n `21`; unknown avg `5.1161` n `1219`
- 1h: commodity avg `-0.0083` n `13`; crypto_alt avg `-0.5807` n `239`; crypto_major avg `-0.7413` n `8`; equity avg `-0.4309` n `168`; fx avg `0.0088` n `6`; index avg `-0.0371` n `27`; metal avg `-0.0485` n `21`; unknown avg `164.0651` n `1225`
- 4h: commodity avg `0.047` n `13`; crypto_alt avg `-0.4376` n `239`; crypto_major avg `-0.5455` n `8`; equity avg `-0.0768` n `168`; fx avg `-0.0136` n `6`; index avg `-0.0208` n `27`; metal avg `0.0114` n `20`; unknown avg `97.2514` n `1199`
- 24h: commodity avg `-0.005` n `13`; crypto_alt avg `0.5716` n `239`; crypto_major avg `1.2501` n `8`; equity avg `1.6133` n `168`; fx avg `0.0106` n `6`; index avg `0.1842` n `27`; metal avg `0.0586` n `20`; unknown avg `167.6821` n `1038`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1473`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1298`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0618`, n `668`, weak_sample_signal
