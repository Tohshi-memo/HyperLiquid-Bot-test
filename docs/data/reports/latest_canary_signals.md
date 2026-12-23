# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T04:37:43.275057+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0258` n `13`; crypto_alt avg `0.0633` n `240`; crypto_major avg `0.4062` n `8`; equity avg `0.1166` n `188`; fx avg `-0.0035` n `6`; index avg `0.0077` n `27`; metal avg `-0.0455` n `21`; unknown avg `0.3277` n `1372`
- 1h: commodity avg `-0.0206` n `13`; crypto_alt avg `0.3416` n `240`; crypto_major avg `0.4566` n `8`; equity avg `0.216` n `188`; fx avg `-0.0299` n `6`; index avg `0.0205` n `27`; metal avg `-0.1063` n `21`; unknown avg `0.3305` n `1340`
- 4h: commodity avg `-0.1382` n `13`; crypto_alt avg `-0.6672` n `240`; crypto_major avg `-0.6344` n `8`; equity avg `-1.0019` n `188`; fx avg `-0.063` n `6`; index avg `-0.1462` n `27`; metal avg `-0.2404` n `21`; unknown avg `0.9037` n `1342`
- 24h: commodity avg `0.541` n `13`; crypto_alt avg `0.8223` n `240`; crypto_major avg `1.9757` n `8`; equity avg `-1.7131` n `188`; fx avg `-0.0144` n `6`; index avg `-0.1062` n `27`; metal avg `-0.1666` n `21`; unknown avg `2.8481` n `1020`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1242`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1094`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0726`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0693`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0643`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0639`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0627`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0623`, n `668`, weak_sample_signal
