# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T00:07:31.470231+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0647` n `13`; crypto_alt avg `0.0219` n `240`; crypto_major avg `0.0079` n `8`; equity avg `0.0192` n `169`; fx avg `0.0072` n `6`; index avg `0.0046` n `27`; metal avg `0.0501` n `21`; unknown avg `0.2975` n `1249`
- 1h: commodity avg `0.1553` n `13`; crypto_alt avg `-0.0592` n `240`; crypto_major avg `-0.2689` n `8`; equity avg `-0.019` n `169`; fx avg `-0.0035` n `6`; index avg `-0.0016` n `27`; metal avg `0.0964` n `21`; unknown avg `0.0617` n `1249`
- 4h: commodity avg `0.0461` n `13`; crypto_alt avg `-0.3864` n `240`; crypto_major avg `-0.241` n `8`; equity avg `-0.1287` n `169`; fx avg `0.0215` n `6`; index avg `-0.0004` n `27`; metal avg `0.0569` n `21`; unknown avg `0.1102` n `1197`
- 24h: commodity avg `0.0958` n `13`; crypto_alt avg `0.0722` n `240`; crypto_major avg `0.9037` n `8`; equity avg `0.1721` n `169`; fx avg `0.0249` n `6`; index avg `0.0424` n `27`; metal avg `0.1244` n `21`; unknown avg `0.1165` n `1048`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1465`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1426`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1311`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0974`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.094`, n `668`, weak_sample_signal
