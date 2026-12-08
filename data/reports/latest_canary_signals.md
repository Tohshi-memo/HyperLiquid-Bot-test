# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T05:37:26.311886+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0628` n `13`; crypto_alt avg `-0.073` n `240`; crypto_major avg `-0.1524` n `8`; equity avg `-0.073` n `169`; fx avg `0.0217` n `6`; index avg `0.0037` n `27`; metal avg `0.0451` n `21`; unknown avg `61.0715` n `1272`
- 1h: commodity avg `0.0569` n `13`; crypto_alt avg `0.2859` n `240`; crypto_major avg `0.1604` n `8`; equity avg `0.0843` n `169`; fx avg `0.0021` n `6`; index avg `0.0384` n `27`; metal avg `-0.0182` n `21`; unknown avg `93.3616` n `1252`
- 4h: commodity avg `0.0883` n `13`; crypto_alt avg `1.0118` n `240`; crypto_major avg `0.899` n `8`; equity avg `1.661` n `169`; fx avg `0.0684` n `6`; index avg `0.216` n `27`; metal avg `0.04` n `21`; unknown avg `10.7361` n `1234`
- 24h: commodity avg `-1.0832` n `13`; crypto_alt avg `0.1687` n `240`; crypto_major avg `-2.1734` n `8`; equity avg `2.8928` n `169`; fx avg `0.1166` n `6`; index avg `0.0626` n `27`; metal avg `-0.075` n `21`; unknown avg `177.2054` n `1000`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1374`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1277`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1209`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1068`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
