# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T20:07:27.717086+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0291` n `13`; crypto_alt avg `-0.0306` n `239`; crypto_major avg `-0.0649` n `8`; equity avg `0.0216` n `168`; fx avg `-0.0033` n `6`; index avg `0.0029` n `27`; metal avg `0.0018` n `21`; unknown avg `2.5225` n `1245`
- 1h: commodity avg `-0.0238` n `13`; crypto_alt avg `-0.2264` n `239`; crypto_major avg `-0.3121` n `8`; equity avg `0.2031` n `168`; fx avg `0.0037` n `6`; index avg `0.0326` n `27`; metal avg `0.03` n `21`; unknown avg `15.7124` n `1245`
- 4h: commodity avg `0.0574` n `13`; crypto_alt avg `0.4512` n `239`; crypto_major avg `0.4768` n `8`; equity avg `0.5956` n `168`; fx avg `-0.019` n `6`; index avg `0.0427` n `27`; metal avg `0.0641` n `20`; unknown avg `2.4236` n `1209`
- 24h: commodity avg `0.027` n `13`; crypto_alt avg `1.01` n `239`; crypto_major avg `2.0058` n `8`; equity avg `2.0466` n `168`; fx avg `0.0083` n `6`; index avg `0.2177` n `27`; metal avg `0.1009` n `20`; unknown avg `169.0951` n `1036`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1632`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.153`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1365`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1346`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0615`, n `668`, weak_sample_signal
