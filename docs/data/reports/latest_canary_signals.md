# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T07:22:34.071338+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0186` n `13`; crypto_alt avg `0.0784` n `240`; crypto_major avg `0.0568` n `8`; equity avg `-0.0632` n `206`; fx avg `0.009` n `6`; index avg `-0.0021` n `27`; metal avg `-0.0488` n `21`; unknown avg `4.532` n `1512`
- 1h: commodity avg `0.0367` n `13`; crypto_alt avg `-0.3969` n `240`; crypto_major avg `-0.4915` n `8`; equity avg `-0.4554` n `206`; fx avg `0.0068` n `6`; index avg `-0.031` n `27`; metal avg `-0.0008` n `21`; unknown avg `1.6986` n `1475`
- 4h: commodity avg `0.1684` n `13`; crypto_alt avg `0.0521` n `240`; crypto_major avg `0.1893` n `8`; equity avg `-0.5013` n `206`; fx avg `-0.0153` n `6`; index avg `-0.051` n `27`; metal avg `0.0228` n `21`; unknown avg `2.347` n `1431`
- 24h: commodity avg `0.3609` n `13`; crypto_alt avg `2.8661` n `240`; crypto_major avg `3.3959` n `8`; equity avg `-1.1194` n `206`; fx avg `-0.1273` n `6`; index avg `-0.1887` n `27`; metal avg `0.8519` n `21`; unknown avg `13.5938` n `1088`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1691`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1632`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1306`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1055`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1045`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1043`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1009`, n `668`, weak_sample_signal
