# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T09:37:25.028939+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0907` n `13`; crypto_alt avg `-0.0582` n `239`; crypto_major avg `-0.0001` n `8`; equity avg `-0.2019` n `168`; fx avg `0.0216` n `6`; index avg `-0.0146` n `27`; metal avg `-0.0319` n `21`; unknown avg `0.2645` n `1265`
- 1h: commodity avg `0.059` n `13`; crypto_alt avg `-0.2678` n `239`; crypto_major avg `-0.2821` n `8`; equity avg `-0.294` n `168`; fx avg `0.0318` n `6`; index avg `-0.0368` n `27`; metal avg `-0.0278` n `21`; unknown avg `-0.1443` n `1255`
- 4h: commodity avg `0.0055` n `13`; crypto_alt avg `-0.2574` n `239`; crypto_major avg `-0.7195` n `8`; equity avg `0.0117` n `168`; fx avg `0.0161` n `6`; index avg `0.0208` n `27`; metal avg `-0.0815` n `21`; unknown avg `0.2871` n `1181`
- 24h: commodity avg `0.2308` n `13`; crypto_alt avg `1.7434` n `239`; crypto_major avg `2.5297` n `8`; equity avg `2.2537` n `168`; fx avg `-0.0916` n `6`; index avg `0.333` n `27`; metal avg `-0.0163` n `20`; unknown avg `244.1366` n `938`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1436`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1359`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0712`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0652`, n `668`, weak_sample_signal
