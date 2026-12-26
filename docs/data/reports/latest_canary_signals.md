# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T08:07:33.321361+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0023` n `13`; crypto_alt avg `-0.1596` n `240`; crypto_major avg `-0.0298` n `8`; equity avg `0.0089` n `198`; fx avg `0.0` n `6`; index avg `-0.0007` n `27`; metal avg `0.0013` n `21`; unknown avg `123.6776` n `1302`
- 1h: commodity avg `-0.0068` n `13`; crypto_alt avg `-0.3305` n `240`; crypto_major avg `0.2959` n `8`; equity avg `0.0176` n `198`; fx avg `0.006` n `6`; index avg `-0.0023` n `27`; metal avg `0.0088` n `21`; unknown avg `126.6824` n `1286`
- 4h: commodity avg `0.0164` n `13`; crypto_alt avg `-0.1705` n `240`; crypto_major avg `0.4656` n `8`; equity avg `0.0826` n `198`; fx avg `-0.0001` n `6`; index avg `0.0004` n `27`; metal avg `0.0122` n `21`; unknown avg `126.6287` n `1268`
- 24h: commodity avg `0.0478` n `13`; crypto_alt avg `-1.3018` n `240`; crypto_major avg `-1.6635` n `8`; equity avg `-0.2123` n `198`; fx avg `0.0018` n `6`; index avg `-0.0242` n `27`; metal avg `0.0251` n `21`; unknown avg `162.6773` n `1038`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1192`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
