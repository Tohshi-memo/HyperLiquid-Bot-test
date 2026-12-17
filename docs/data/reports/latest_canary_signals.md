# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T11:52:27.528452+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0286` n `13`; crypto_alt avg `0.2538` n `240`; crypto_major avg `0.1717` n `8`; equity avg `0.2887` n `170`; fx avg `0.0242` n `6`; index avg `0.0155` n `27`; metal avg `0.0532` n `21`; unknown avg `-0.1843` n `1280`
- 1h: commodity avg `0.1444` n `13`; crypto_alt avg `0.2189` n `240`; crypto_major avg `0.4392` n `8`; equity avg `0.0506` n `170`; fx avg `0.0166` n `6`; index avg `-0.0113` n `27`; metal avg `0.0254` n `21`; unknown avg `0.0681` n `1258`
- 4h: commodity avg `0.1874` n `13`; crypto_alt avg `0.8028` n `240`; crypto_major avg `0.9823` n `8`; equity avg `1.2421` n `170`; fx avg `0.0411` n `6`; index avg `0.1227` n `27`; metal avg `0.0203` n `21`; unknown avg `0.2706` n `1170`
- 24h: commodity avg `1.0135` n `13`; crypto_alt avg `3.4597` n `240`; crypto_major avg `3.2809` n `8`; equity avg `4.5367` n `170`; fx avg `-0.0529` n `6`; index avg `0.406` n `27`; metal avg `0.5754` n `21`; unknown avg `2.6367` n `1099`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1697`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1234`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1173`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0727`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0718`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0699`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
