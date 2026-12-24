# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T07:37:32.729358+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0238` n `13`; crypto_alt avg `0.2314` n `240`; crypto_major avg `0.1007` n `8`; equity avg `0.0329` n `196`; fx avg `-0.0058` n `6`; index avg `0.0002` n `27`; metal avg `-0.0142` n `21`; unknown avg `0.7175` n `1364`
- 1h: commodity avg `0.0118` n `13`; crypto_alt avg `0.3732` n `240`; crypto_major avg `0.2433` n `8`; equity avg `0.0302` n `196`; fx avg `0.0036` n `6`; index avg `-0.002` n `27`; metal avg `-0.0259` n `21`; unknown avg `1.032` n `1340`
- 4h: commodity avg `-0.1045` n `13`; crypto_alt avg `0.7986` n `240`; crypto_major avg `1.2583` n `8`; equity avg `0.3044` n `196`; fx avg `-0.0108` n `6`; index avg `0.0082` n `27`; metal avg `0.1971` n `21`; unknown avg `3.2488` n `1278`
- 24h: commodity avg `-0.5555` n `13`; crypto_alt avg `1.7886` n `240`; crypto_major avg `1.9114` n `8`; equity avg `1.6248` n `196`; fx avg `-0.0285` n `6`; index avg `0.1141` n `27`; metal avg `0.7821` n `21`; unknown avg `26.5191` n `1074`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1331`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0943`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
