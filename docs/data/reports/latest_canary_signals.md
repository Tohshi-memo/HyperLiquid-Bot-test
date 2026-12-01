# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T14:52:26.052312+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0184` n `13`; crypto_alt avg `0.8405` n `240`; crypto_major avg `0.8349` n `8`; equity avg `1.3561` n `168`; fx avg `-0.0019` n `6`; index avg `0.0889` n `27`; metal avg `0.1486` n `21`; unknown avg `1.7129` n `1266`
- 1h: commodity avg `0.3765` n `13`; crypto_alt avg `0.4179` n `240`; crypto_major avg `0.3958` n `8`; equity avg `0.6021` n `168`; fx avg `-0.0003` n `6`; index avg `0.0303` n `27`; metal avg `-0.0278` n `21`; unknown avg `1.6494` n `1260`
- 4h: commodity avg `0.8932` n `13`; crypto_alt avg `0.0451` n `240`; crypto_major avg `-0.1988` n `8`; equity avg `0.4644` n `168`; fx avg `-0.0751` n `6`; index avg `0.0239` n `27`; metal avg `-0.0937` n `21`; unknown avg `160.7735` n `1250`
- 24h: commodity avg `0.8547` n `13`; crypto_alt avg `3.5524` n `240`; crypto_major avg `3.7816` n `8`; equity avg `2.5602` n `168`; fx avg `0.0492` n `6`; index avg `0.2327` n `27`; metal avg `0.296` n `21`; unknown avg `46.0256` n `1120`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0629`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0521`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0517`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0495`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0495`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.046`, n `668`, weak_sample_signal
