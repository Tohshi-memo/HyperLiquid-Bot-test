# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T10:07:29.383170+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0043` n `13`; crypto_alt avg `0.3211` n `240`; crypto_major avg `0.6658` n `8`; equity avg `0.1392` n `169`; fx avg `-0.004` n `6`; index avg `0.0117` n `27`; metal avg `0.0057` n `21`; unknown avg `1.4523` n `1221`
- 1h: commodity avg `0.0112` n `13`; crypto_alt avg `0.7216` n `240`; crypto_major avg `1.2912` n `8`; equity avg `0.2333` n `169`; fx avg `-0.0139` n `6`; index avg `0.0119` n `27`; metal avg `0.0299` n `21`; unknown avg `1.3963` n `1197`
- 4h: commodity avg `0.0123` n `13`; crypto_alt avg `1.7454` n `240`; crypto_major avg `1.5402` n `8`; equity avg `0.3197` n `169`; fx avg `-0.0015` n `6`; index avg `0.0166` n `27`; metal avg `0.0448` n `21`; unknown avg `1.3189` n `1159`
- 24h: commodity avg `0.0417` n `13`; crypto_alt avg `1.3899` n `240`; crypto_major avg `1.2795` n `8`; equity avg `0.2659` n `169`; fx avg `0.0666` n `6`; index avg `-0.062` n `27`; metal avg `0.0306` n `21`; unknown avg `252.5428` n `1037`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1387`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1137`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.094`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0684`, n `668`, weak_sample_signal
