# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T19:22:29.020574+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0124` n `13`; crypto_alt avg `-0.0636` n `240`; crypto_major avg `-0.1484` n `8`; equity avg `-0.0037` n `169`; fx avg `-0.0019` n `6`; index avg `0.0022` n `27`; metal avg `0.0046` n `21`; unknown avg `0.1454` n `1275`
- 1h: commodity avg `0.0147` n `13`; crypto_alt avg `-0.0602` n `240`; crypto_major avg `-0.1862` n `8`; equity avg `-0.0221` n `169`; fx avg `0.0013` n `6`; index avg `0.0022` n `27`; metal avg `0.0107` n `21`; unknown avg `0.2747` n `1261`
- 4h: commodity avg `-0.0495` n `13`; crypto_alt avg `-0.1499` n `240`; crypto_major avg `-0.0792` n `8`; equity avg `-0.0587` n `169`; fx avg `-0.002` n `6`; index avg `-0.0036` n `27`; metal avg `0.0111` n `21`; unknown avg `0.672` n `1211`
- 24h: commodity avg `-0.0326` n `13`; crypto_alt avg `0.3103` n `240`; crypto_major avg `0.8135` n `8`; equity avg `0.17` n `169`; fx avg `0.0067` n `6`; index avg `0.0286` n `27`; metal avg `0.0304` n `21`; unknown avg `0.2978` n `1060`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1463`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1456`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1301`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1042`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
