# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T13:22:32.217075+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0043` n `13`; crypto_alt avg `0.1394` n `240`; crypto_major avg `0.1342` n `8`; equity avg `0.0178` n `198`; fx avg `-0.0003` n `6`; index avg `0.0038` n `27`; metal avg `0.0077` n `21`; unknown avg `-0.0589` n `1376`
- 1h: commodity avg `0.002` n `13`; crypto_alt avg `0.2182` n `240`; crypto_major avg `0.366` n `8`; equity avg `0.0427` n `198`; fx avg `0.0005` n `6`; index avg `0.0053` n `27`; metal avg `0.0123` n `21`; unknown avg `3.8624` n `1358`
- 4h: commodity avg `0.0012` n `13`; crypto_alt avg `0.047` n `240`; crypto_major avg `0.3952` n `8`; equity avg `0.0624` n `198`; fx avg `-0.0017` n `6`; index avg `0.0087` n `27`; metal avg `0.0153` n `21`; unknown avg `12.2946` n `1340`
- 24h: commodity avg `-0.1522` n `13`; crypto_alt avg `-0.427` n `240`; crypto_major avg `-0.5411` n `8`; equity avg `-0.0809` n `198`; fx avg `0.0297` n `6`; index avg `-0.0072` n `27`; metal avg `0.0246` n `21`; unknown avg `246.543` n `1048`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
