# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T14:22:36.309239+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0018` n `13`; crypto_alt avg `-0.0547` n `239`; crypto_major avg `-0.0451` n `8`; equity avg `-0.1412` n `168`; fx avg `0.0123` n `6`; index avg `-0.0124` n `27`; metal avg `0.0034` n `21`; unknown avg `-0.0413` n `1265`
- 1h: commodity avg `0.3771` n `13`; crypto_alt avg `-0.2931` n `239`; crypto_major avg `-0.0584` n `8`; equity avg `-0.3089` n `168`; fx avg `-0.0165` n `6`; index avg `-0.0275` n `27`; metal avg `-0.1518` n `21`; unknown avg `1.472` n `1261`
- 4h: commodity avg `0.6863` n `13`; crypto_alt avg `-0.4279` n `239`; crypto_major avg `-0.3715` n `8`; equity avg `0.0993` n `168`; fx avg `-0.0593` n `6`; index avg `0.0035` n `27`; metal avg `-0.1022` n `21`; unknown avg `192.7772` n `1251`
- 24h: commodity avg `0.6433` n `13`; crypto_alt avg `3.0812` n `239`; crypto_major avg `3.2011` n `8`; equity avg `3.1901` n `168`; fx avg `0.0522` n `6`; index avg `0.2125` n `27`; metal avg `0.275` n `21`; unknown avg `45.3983` n `1121`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.062`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0521`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0492`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0474`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0437`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0426`, n `668`, weak_sample_signal
