# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T18:57:29.163608+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0001` n `13`; crypto_alt avg `-0.0737` n `240`; crypto_major avg `0.2017` n `8`; equity avg `-0.0057` n `170`; fx avg `-0.0054` n `6`; index avg `-0.0024` n `27`; metal avg `0.0046` n `21`; unknown avg `0.7219` n `1288`
- 1h: commodity avg `0.0064` n `13`; crypto_alt avg `-0.0015` n `240`; crypto_major avg `0.2701` n `8`; equity avg `-0.0385` n `170`; fx avg `0.0033` n `6`; index avg `-0.001` n `27`; metal avg `0.0087` n `21`; unknown avg `0.0416` n `1248`
- 4h: commodity avg `0.0047` n `13`; crypto_alt avg `-0.6788` n `240`; crypto_major avg `-0.7494` n `8`; equity avg `-0.1899` n `170`; fx avg `0.013` n `6`; index avg `-0.0205` n `27`; metal avg `-0.0147` n `21`; unknown avg `0.5272` n `1210`
- 24h: commodity avg `-0.161` n `13`; crypto_alt avg `1.2702` n `240`; crypto_major avg `2.231` n `8`; equity avg `0.6989` n `170`; fx avg `0.0668` n `6`; index avg `-0.0115` n `27`; metal avg `0.0202` n `21`; unknown avg `26.5343` n `915`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0622`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
