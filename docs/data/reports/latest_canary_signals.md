# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T14:52:30.197511+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0007` n `13`; crypto_alt avg `-0.0476` n `240`; crypto_major avg `0.0001` n `8`; equity avg `-0.0088` n `170`; fx avg `0.0007` n `6`; index avg `0.0016` n `27`; metal avg `0.0054` n `21`; unknown avg `0.297` n `1290`
- 1h: commodity avg `-0.0036` n `13`; crypto_alt avg `0.0142` n `240`; crypto_major avg `0.0262` n `8`; equity avg `-0.0356` n `170`; fx avg `0.0034` n `6`; index avg `-0.0074` n `27`; metal avg `0.0035` n `21`; unknown avg `0.2929` n `1270`
- 4h: commodity avg `0.0176` n `13`; crypto_alt avg `-0.079` n `240`; crypto_major avg `0.0449` n `8`; equity avg `0.001` n `170`; fx avg `0.0065` n `6`; index avg `-0.0005` n `27`; metal avg `-0.0011` n `21`; unknown avg `0.6911` n `1256`
- 24h: commodity avg `-0.0748` n `13`; crypto_alt avg `3.3592` n `240`; crypto_major avg `4.9834` n `8`; equity avg `1.7282` n `170`; fx avg `0.0025` n `6`; index avg `0.1428` n `27`; metal avg `0.3134` n `21`; unknown avg `4.8403` n `951`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
