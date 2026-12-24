# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T09:22:34.507328+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0525` n `13`; crypto_alt avg `-0.0891` n `240`; crypto_major avg `0.0295` n `8`; equity avg `0.0433` n `198`; fx avg `-0.0064` n `6`; index avg `0.0066` n `27`; metal avg `0.0098` n `21`; unknown avg `0.045` n `1368`
- 1h: commodity avg `-0.0859` n `13`; crypto_alt avg `0.1251` n `240`; crypto_major avg `0.0906` n `8`; equity avg `0.0604` n `198`; fx avg `-0.0423` n `6`; index avg `-0.0209` n `27`; metal avg `0.0106` n `21`; unknown avg `256.0274` n `1346`
- 4h: commodity avg `-0.2663` n `13`; crypto_alt avg `1.3553` n `240`; crypto_major avg `1.2601` n `8`; equity avg `0.2938` n `198`; fx avg `-0.0147` n `6`; index avg `-0.0284` n `27`; metal avg `0.158` n `21`; unknown avg `14.0075` n `1268`
- 24h: commodity avg `-0.5563` n `13`; crypto_alt avg `1.7506` n `240`; crypto_major avg `2.2191` n `8`; equity avg `1.816` n `197`; fx avg `-0.0767` n `6`; index avg `0.0796` n `27`; metal avg `0.7493` n `21`; unknown avg `25.9643` n `1073`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1375`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1036`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0986`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
