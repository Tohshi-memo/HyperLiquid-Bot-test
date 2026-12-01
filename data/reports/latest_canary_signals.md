# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T12:22:27.050486+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.061` n `13`; crypto_alt avg `-0.0159` n `239`; crypto_major avg `0.0062` n `8`; equity avg `-0.0188` n `168`; fx avg `-0.0124` n `6`; index avg `-0.0021` n `27`; metal avg `0.0385` n `21`; unknown avg `0.0105` n `1265`
- 1h: commodity avg `0.2101` n `13`; crypto_alt avg `0.0534` n `239`; crypto_major avg `-0.0602` n `8`; equity avg `0.275` n `168`; fx avg `-0.0051` n `6`; index avg `0.0073` n `27`; metal avg `-0.0001` n `21`; unknown avg `1.2813` n `1253`
- 4h: commodity avg `0.0732` n `13`; crypto_alt avg `0.6101` n `239`; crypto_major avg `0.8415` n `8`; equity avg `1.6115` n `168`; fx avg `0.0174` n `6`; index avg `0.1022` n `27`; metal avg `0.2394` n `21`; unknown avg `3.7005` n `1249`
- 24h: commodity avg `0.1622` n `13`; crypto_alt avg `3.004` n `239`; crypto_major avg `3.4325` n `8`; equity avg `3.5328` n `168`; fx avg `0.0066` n `6`; index avg `0.2542` n `27`; metal avg `0.2377` n `21`; unknown avg `45.3955` n `1119`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0637`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.063`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0536`, n `668`, weak_sample_signal
