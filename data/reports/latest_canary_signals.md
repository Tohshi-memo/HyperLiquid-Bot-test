# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T15:37:43.967771+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0059` n `13`; crypto_alt avg `0.0842` n `240`; crypto_major avg `0.1186` n `8`; equity avg `0.013` n `170`; fx avg `0.0033` n `6`; index avg `0.0005` n `27`; metal avg `0.0037` n `21`; unknown avg `-0.0039` n `1286`
- 1h: commodity avg `0.0016` n `13`; crypto_alt avg `0.0704` n `240`; crypto_major avg `0.2143` n `8`; equity avg `0.036` n `170`; fx avg `0.0039` n `6`; index avg `0.0015` n `27`; metal avg `0.0065` n `21`; unknown avg `-0.0484` n `1264`
- 4h: commodity avg `0.0292` n `13`; crypto_alt avg `-0.1007` n `240`; crypto_major avg `0.0237` n `8`; equity avg `0.0231` n `170`; fx avg `0.0097` n `6`; index avg `0.0044` n `27`; metal avg `-0.0083` n `21`; unknown avg `0.2389` n `1252`
- 24h: commodity avg `-0.2287` n `13`; crypto_alt avg `3.9219` n `240`; crypto_major avg `4.9636` n `8`; equity avg `2.183` n `170`; fx avg `0.0278` n `6`; index avg `0.1573` n `27`; metal avg `0.2605` n `21`; unknown avg `15.0374` n `951`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1147`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0756`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0682`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0682`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
