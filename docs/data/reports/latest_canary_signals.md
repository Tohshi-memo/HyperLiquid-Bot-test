# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T15:52:26.896324+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0037` n `13`; crypto_alt avg `0.0097` n `240`; crypto_major avg `-0.0977` n `8`; equity avg `-0.0099` n `170`; fx avg `0.0049` n `6`; index avg `-0.0012` n `27`; metal avg `0.002` n `21`; unknown avg `2.1546` n `1288`
- 1h: commodity avg `-0.0015` n `13`; crypto_alt avg `0.1277` n `240`; crypto_major avg `0.1163` n `8`; equity avg `0.0349` n `170`; fx avg `0.0081` n `6`; index avg `-0.0013` n `27`; metal avg `0.0032` n `21`; unknown avg `1.4157` n `1262`
- 4h: commodity avg `0.0232` n `13`; crypto_alt avg `-0.0511` n `240`; crypto_major avg `-0.0763` n `8`; equity avg `0.0228` n `170`; fx avg `0.0136` n `6`; index avg `0.0022` n `27`; metal avg `-0.0023` n `21`; unknown avg `1.3754` n `1250`
- 24h: commodity avg `-0.1663` n `13`; crypto_alt avg `3.6751` n `240`; crypto_major avg `4.7286` n `8`; equity avg `1.7313` n `170`; fx avg `0.0358` n `6`; index avg `0.0961` n `27`; metal avg `0.2552` n `21`; unknown avg `15.6571` n `951`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0755`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0748`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0687`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
