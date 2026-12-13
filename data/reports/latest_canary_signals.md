# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T13:22:26.488235+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `76.33` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0025` n `13`; crypto_alt avg `-0.0164` n `240`; crypto_major avg `0.0124` n `8`; equity avg `0.0214` n `169`; fx avg `-0.0044` n `6`; index avg `0.0049` n `27`; metal avg `-0.0007` n `21`; unknown avg `-0.0283` n `1279`
- 1h: commodity avg `-0.0143` n `13`; crypto_alt avg `0.1225` n `240`; crypto_major avg `0.1949` n `8`; equity avg `0.1127` n `169`; fx avg `-0.0251` n `6`; index avg `0.0122` n `27`; metal avg `0.0092` n `21`; unknown avg `0.0715` n `1268`
- 4h: commodity avg `-0.0093` n `13`; crypto_alt avg `-0.3883` n `240`; crypto_major avg `-0.7797` n `8`; equity avg `-0.286` n `169`; fx avg `-0.0069` n `6`; index avg `-0.0217` n `27`; metal avg `0.0069` n `21`; unknown avg `55.6386` n `1222`
- 24h: commodity avg `0.0309` n `13`; crypto_alt avg `0.679` n `240`; crypto_major avg `0.1702` n `8`; equity avg `0.2335` n `169`; fx avg `-0.0013` n `6`; index avg `0.031` n `27`; metal avg `0.0532` n `21`; unknown avg `3.1567` n `1105`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1686`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.149`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.147`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1161`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1048`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0985`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
