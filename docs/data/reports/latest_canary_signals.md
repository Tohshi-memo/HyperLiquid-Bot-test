# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T06:07:31.821436+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.061` n `13`; crypto_alt avg `-0.0597` n `239`; crypto_major avg `-0.1098` n `8`; equity avg `-0.0004` n `168`; fx avg `-0.0314` n `6`; index avg `-0.0063` n `27`; metal avg `0.1162` n `21`; unknown avg `0.0866` n `1235`
- 1h: commodity avg `-0.1052` n `13`; crypto_alt avg `-0.2713` n `239`; crypto_major avg `-0.6373` n `8`; equity avg `-0.0958` n `168`; fx avg `-0.0645` n `6`; index avg `0.0104` n `27`; metal avg `-0.0177` n `21`; unknown avg `0.3119` n `1235`
- 4h: commodity avg `0.1666` n `13`; crypto_alt avg `0.5527` n `239`; crypto_major avg `0.9934` n `8`; equity avg `1.2349` n `168`; fx avg `-0.1332` n `6`; index avg `0.1503` n `27`; metal avg `0.1112` n `21`; unknown avg `2.2522` n `1219`
- 24h: commodity avg `0.0829` n `13`; crypto_alt avg `0.7904` n `239`; crypto_major avg `1.5135` n `8`; equity avg `1.8138` n `168`; fx avg `-0.145` n `6`; index avg `0.2649` n `27`; metal avg `0.1288` n `20`; unknown avg `183.1949` n `964`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1455`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1351`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1183`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1145`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0693`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.064`, n `668`, weak_sample_signal
