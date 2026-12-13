# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T11:07:24.435353+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0036` n `13`; crypto_alt avg `0.0273` n `240`; crypto_major avg `0.0939` n `8`; equity avg `0.0232` n `169`; fx avg `0.0041` n `6`; index avg `0.0031` n `27`; metal avg `0.001` n `21`; unknown avg `0.2785` n `1262`
- 1h: commodity avg `-0.0036` n `13`; crypto_alt avg `-0.0887` n `240`; crypto_major avg `-0.3971` n `8`; equity avg `-0.0959` n `169`; fx avg `-0.0013` n `6`; index avg `-0.0122` n `27`; metal avg `0.0018` n `21`; unknown avg `0.9223` n `1262`
- 4h: commodity avg `-0.0166` n `13`; crypto_alt avg `-0.6444` n `240`; crypto_major avg `-0.9993` n `8`; equity avg `-0.2102` n `169`; fx avg `-0.0063` n `6`; index avg `-0.0148` n `27`; metal avg `0.0006` n `21`; unknown avg `1.4483` n `1226`
- 24h: commodity avg `0.0699` n `13`; crypto_alt avg `0.6547` n `240`; crypto_major avg `0.3182` n `8`; equity avg `0.3257` n `169`; fx avg `0.0137` n `6`; index avg `0.0219` n `27`; metal avg `0.0409` n `21`; unknown avg `110.6034` n `1087`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1517`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1511`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1184`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0924`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
