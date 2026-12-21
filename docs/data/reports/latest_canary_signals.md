# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T13:22:31.765385+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.04` n `13`; crypto_alt avg `-0.1105` n `240`; crypto_major avg `-0.1854` n `8`; equity avg `-0.0957` n `186`; fx avg `0.0065` n `6`; index avg `-0.0133` n `27`; metal avg `-0.0104` n `21`; unknown avg `1.2988` n `1289`
- 1h: commodity avg `0.0896` n `13`; crypto_alt avg `-0.1022` n `240`; crypto_major avg `-0.2353` n `8`; equity avg `0.047` n `186`; fx avg `0.0162` n `6`; index avg `-0.0092` n `27`; metal avg `-0.0462` n `21`; unknown avg `0.347` n `1271`
- 4h: commodity avg `0.2498` n `13`; crypto_alt avg `-0.7555` n `240`; crypto_major avg `-0.6139` n `8`; equity avg `-0.5056` n `186`; fx avg `0.0429` n `6`; index avg `-0.0158` n `27`; metal avg `-0.0353` n `21`; unknown avg `0.5177` n `1237`
- 24h: commodity avg `0.0189` n `13`; crypto_alt avg `-3.8808` n `240`; crypto_major avg `-3.9891` n `8`; equity avg `0.5073` n `186`; fx avg `-0.082` n `6`; index avg `0.0829` n `27`; metal avg `-0.1175` n `21`; unknown avg `0.9547` n `861`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1198`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0691`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0565`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0565`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0559`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0539`, n `668`, weak_sample_signal
