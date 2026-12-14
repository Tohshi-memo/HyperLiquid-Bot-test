# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T01:37:28.143384+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0208` n `13`; crypto_alt avg `-0.0359` n `240`; crypto_major avg `-0.2623` n `8`; equity avg `-0.444` n `169`; fx avg `0.0011` n `6`; index avg `-0.0417` n `27`; metal avg `-0.1601` n `21`; unknown avg `0.2719` n `1275`
- 1h: commodity avg `0.0542` n `13`; crypto_alt avg `0.0693` n `240`; crypto_major avg `-0.3231` n `8`; equity avg `-0.1342` n `169`; fx avg `-0.0456` n `6`; index avg `0.0066` n `27`; metal avg `-0.2008` n `21`; unknown avg `1.3484` n `1255`
- 4h: commodity avg `0.0941` n `13`; crypto_alt avg `0.0844` n `240`; crypto_major avg `-0.478` n `8`; equity avg `-0.3127` n `169`; fx avg `-0.0788` n `6`; index avg `0.0147` n `27`; metal avg `-0.1566` n `21`; unknown avg `0.9697` n `1201`
- 24h: commodity avg `0.1238` n `13`; crypto_alt avg `-0.119` n `240`; crypto_major avg `0.3832` n `8`; equity avg `-0.0552` n `169`; fx avg `-0.0613` n `6`; index avg `0.038` n `27`; metal avg `-0.1409` n `21`; unknown avg `0.664` n `1040`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1499`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1492`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1352`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1116`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1053`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0966`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
