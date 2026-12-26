# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T16:07:30.662768+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0195` n `13`; crypto_alt avg `-0.032` n `240`; crypto_major avg `0.0194` n `8`; equity avg `0.0541` n `200`; fx avg `0.0041` n `6`; index avg `0.0108` n `27`; metal avg `0.0006` n `21`; unknown avg `-0.2221` n `1340`
- 1h: commodity avg `0.0119` n `13`; crypto_alt avg `-0.1913` n `240`; crypto_major avg `0.015` n `8`; equity avg `0.099` n `200`; fx avg `0.0042` n `6`; index avg `0.0035` n `27`; metal avg `-0.0007` n `21`; unknown avg `4.8004` n `1336`
- 4h: commodity avg `0.0045` n `13`; crypto_alt avg `-0.0739` n `240`; crypto_major avg `0.1569` n `8`; equity avg `0.0819` n `200`; fx avg `0.0213` n `6`; index avg `0.0025` n `27`; metal avg `0.0146` n `21`; unknown avg `3.7581` n `1338`
- 24h: commodity avg `-0.1503` n `13`; crypto_alt avg `0.0693` n `240`; crypto_major avg `-0.0806` n `8`; equity avg `0.3008` n `200`; fx avg `0.0477` n `6`; index avg `0.0141` n `27`; metal avg `-0.0034` n `21`; unknown avg `112.2694` n `1042`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0973`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0658`, n `668`, weak_sample_signal
