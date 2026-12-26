# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T02:52:33.640487+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0182` n `13`; crypto_alt avg `-0.1994` n `240`; crypto_major avg `-0.6554` n `8`; equity avg `-0.052` n `198`; fx avg `-0.0005` n `6`; index avg `-0.0014` n `27`; metal avg `-0.013` n `21`; unknown avg `10.9606` n `1372`
- 1h: commodity avg `-0.0281` n `13`; crypto_alt avg `-0.2286` n `240`; crypto_major avg `-0.7968` n `8`; equity avg `-0.0889` n `198`; fx avg `0.0088` n `6`; index avg `0.0009` n `27`; metal avg `-0.0113` n `21`; unknown avg `8.7303` n `1354`
- 4h: commodity avg `-0.0598` n `13`; crypto_alt avg `0.4886` n `240`; crypto_major avg `-0.6854` n `8`; equity avg `-0.0605` n `198`; fx avg `0.0149` n `6`; index avg `0.0016` n `27`; metal avg `-0.0349` n `21`; unknown avg `130.1319` n `1288`
- 24h: commodity avg `0.0667` n `13`; crypto_alt avg `0.2674` n `240`; crypto_major avg `-0.2424` n `8`; equity avg `-0.3196` n `198`; fx avg `0.023` n `6`; index avg `-0.0458` n `27`; metal avg `0.0545` n `21`; unknown avg `160.2764` n `1072`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0716`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal
