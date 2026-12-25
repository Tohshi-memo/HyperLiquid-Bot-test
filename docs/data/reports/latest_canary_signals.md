# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T20:52:52.102022+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0099` n `13`; crypto_alt avg `-0.0516` n `240`; crypto_major avg `-0.0577` n `8`; equity avg `-0.0064` n `198`; fx avg `0.0` n `6`; index avg `0.005` n `27`; metal avg `0.0005` n `21`; unknown avg `0.028` n `1370`
- 1h: commodity avg `0.0573` n `13`; crypto_alt avg `-0.0063` n `240`; crypto_major avg `-0.0674` n `8`; equity avg `-0.0037` n `198`; fx avg `-0.0039` n `6`; index avg `0.0105` n `27`; metal avg `0.0017` n `21`; unknown avg `29.4764` n `1338`
- 4h: commodity avg `-0.0188` n `13`; crypto_alt avg `0.0071` n `240`; crypto_major avg `0.0062` n `8`; equity avg `0.0168` n `198`; fx avg `-0.0085` n `6`; index avg `0.0162` n `27`; metal avg `-0.0106` n `21`; unknown avg `29.0809` n `1340`
- 24h: commodity avg `0.1116` n `13`; crypto_alt avg `0.496` n `240`; crypto_major avg `1.2976` n `8`; equity avg `-0.1135` n `198`; fx avg `-0.0378` n `6`; index avg `-0.0291` n `27`; metal avg `0.1051` n `21`; unknown avg `48.2511` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1127`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0778`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
