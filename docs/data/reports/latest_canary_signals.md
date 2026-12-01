# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T07:22:25.102188+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0437` n `13`; crypto_alt avg `-0.0001` n `239`; crypto_major avg `-0.0348` n `8`; equity avg `-0.2452` n `168`; fx avg `-0.0134` n `6`; index avg `-0.0332` n `27`; metal avg `-0.1264` n `21`; unknown avg `158.001` n `1265`
- 1h: commodity avg `0.0245` n `13`; crypto_alt avg `-0.0666` n `239`; crypto_major avg `-0.04` n `8`; equity avg `-0.235` n `168`; fx avg `0.0226` n `6`; index avg `-0.0375` n `27`; metal avg `0.0386` n `21`; unknown avg `0.3619` n `1257`
- 4h: commodity avg `0.2787` n `13`; crypto_alt avg `-0.4782` n `239`; crypto_major avg `-0.5173` n `8`; equity avg `-1.3439` n `168`; fx avg `0.0508` n `6`; index avg `-0.1576` n `27`; metal avg `0.2067` n `21`; unknown avg `163.8442` n `1221`
- 24h: commodity avg `-0.0891` n `13`; crypto_alt avg `2.0587` n `239`; crypto_major avg `1.2809` n `8`; equity avg `0.6838` n `168`; fx avg `-0.1161` n `6`; index avg `0.0333` n `27`; metal avg `-0.3793` n `21`; unknown avg `53.4464` n `1039`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0583`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0523`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0488`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0464`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0423`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0397`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `-0.0378`, n `668`, weak_sample_signal
