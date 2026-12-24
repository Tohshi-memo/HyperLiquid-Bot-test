# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T13:22:55.861586+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0562` n `13`; crypto_alt avg `0.1346` n `240`; crypto_major avg `0.066` n `8`; equity avg `0.007` n `198`; fx avg `-0.0007` n `6`; index avg `0.0077` n `27`; metal avg `-0.0244` n `21`; unknown avg `-0.2754` n `1366`
- 1h: commodity avg `-0.086` n `13`; crypto_alt avg `0.2104` n `240`; crypto_major avg `0.2282` n `8`; equity avg `-0.0486` n `198`; fx avg `-0.0061` n `6`; index avg `0.0084` n `27`; metal avg `0.0042` n `21`; unknown avg `0.4181` n `1350`
- 4h: commodity avg `-0.0062` n `13`; crypto_alt avg `0.5043` n `240`; crypto_major avg `0.1484` n `8`; equity avg `0.0611` n `198`; fx avg `0.0423` n `6`; index avg `0.0334` n `27`; metal avg `-0.1609` n `21`; unknown avg `0.2384` n `1336`
- 24h: commodity avg `-0.5459` n `13`; crypto_alt avg `2.4286` n `240`; crypto_major avg `2.726` n `8`; equity avg `2.122` n `197`; fx avg `0.0141` n `6`; index avg `0.1443` n `27`; metal avg `0.5526` n `21`; unknown avg `24.856` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1278`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1271`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1013`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
