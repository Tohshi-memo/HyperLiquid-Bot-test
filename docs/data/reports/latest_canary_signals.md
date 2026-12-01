# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T12:07:34.369699+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0715` n `13`; crypto_alt avg `0.0072` n `239`; crypto_major avg `0.0884` n `8`; equity avg `0.0297` n `168`; fx avg `-0.0076` n `6`; index avg `-0.0096` n `27`; metal avg `-0.017` n `21`; unknown avg `-0.0252` n `1245`
- 1h: commodity avg `0.2073` n `13`; crypto_alt avg `-0.1189` n `239`; crypto_major avg `-0.2397` n `8`; equity avg `0.2322` n `168`; fx avg `-0.0008` n `6`; index avg `0.0051` n `27`; metal avg `-0.0045` n `21`; unknown avg `0.8919` n `1251`
- 4h: commodity avg `0.0854` n `13`; crypto_alt avg `0.5939` n `239`; crypto_major avg `0.7494` n `8`; equity avg `1.6787` n `168`; fx avg `0.0237` n `6`; index avg `0.1098` n `27`; metal avg `0.2035` n `21`; unknown avg `3.4257` n `1245`
- 24h: commodity avg `0.0388` n `13`; crypto_alt avg `3.1112` n `239`; crypto_major avg `3.4964` n `8`; equity avg `3.7724` n `168`; fx avg `0.0177` n `6`; index avg `0.2944` n `27`; metal avg `0.2427` n `21`; unknown avg `44.1202` n `1117`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.064`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0634`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0581`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0538`, n `668`, weak_sample_signal
