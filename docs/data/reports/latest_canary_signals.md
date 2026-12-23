# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T13:22:47.691566+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0558` n `13`; crypto_alt avg `-0.2115` n `240`; crypto_major avg `-0.2845` n `8`; equity avg `-0.1575` n `188`; fx avg `0.0022` n `6`; index avg `-0.021` n `27`; metal avg `-0.0077` n `21`; unknown avg `0.6956` n `1376`
- 1h: commodity avg `0.044` n `13`; crypto_alt avg `0.1179` n `240`; crypto_major avg `-0.3708` n `8`; equity avg `-0.1022` n `188`; fx avg `-0.0004` n `6`; index avg `-0.0068` n `27`; metal avg `-0.0163` n `21`; unknown avg `0.3707` n `1358`
- 4h: commodity avg `-0.0173` n `13`; crypto_alt avg `-0.1571` n `240`; crypto_major avg `-0.3457` n `8`; equity avg `-0.2355` n `188`; fx avg `-0.0485` n `6`; index avg `-0.0311` n `27`; metal avg `0.0296` n `21`; unknown avg `53.5156` n `1340`
- 24h: commodity avg `-0.7378` n `13`; crypto_alt avg `2.3295` n `240`; crypto_major avg `2.8754` n `8`; equity avg `0.3967` n `188`; fx avg `-0.0811` n `6`; index avg `0.1342` n `27`; metal avg `0.2931` n `21`; unknown avg `3.3129` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1543`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1054`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0699`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0579`, n `668`, weak_sample_signal
