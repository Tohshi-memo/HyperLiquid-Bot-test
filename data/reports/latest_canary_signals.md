# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T08:37:56.143233+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1609` n `13`; crypto_alt avg `0.5227` n `240`; crypto_major avg `0.7944` n `8`; equity avg `-0.0632` n `188`; fx avg `-0.0103` n `6`; index avg `-0.0087` n `27`; metal avg `0.014` n `21`; unknown avg `2.26` n `1290`
- 1h: commodity avg `0.2279` n `13`; crypto_alt avg `0.7926` n `240`; crypto_major avg `0.9255` n `8`; equity avg `-0.1532` n `188`; fx avg `0.0459` n `6`; index avg `-0.0106` n `27`; metal avg `-0.0039` n `21`; unknown avg `5.2774` n `1230`
- 4h: commodity avg `0.4788` n `13`; crypto_alt avg `-0.4053` n `240`; crypto_major avg `-0.7942` n `8`; equity avg `-1.1676` n `188`; fx avg `0.0441` n `6`; index avg `-0.1001` n `27`; metal avg `-0.0543` n `21`; unknown avg `5.7576` n `1212`
- 24h: commodity avg `0.8905` n `13`; crypto_alt avg `-1.8322` n `240`; crypto_major avg `-1.2338` n `8`; equity avg `-3.0429` n `187`; fx avg `0.1296` n `6`; index avg `-0.2494` n `27`; metal avg `-0.3757` n `21`; unknown avg `0.2264` n `958`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1273`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1113`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0767`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0656`, n `668`, weak_sample_signal
