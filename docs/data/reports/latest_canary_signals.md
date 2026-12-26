# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T23:07:29.691309+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0031` n `13`; crypto_alt avg `0.0919` n `240`; crypto_major avg `0.1352` n `8`; equity avg `0.0588` n `206`; fx avg `0.0` n `6`; index avg `-0.0017` n `27`; metal avg `0.0017` n `21`; unknown avg `-0.0342` n `1353`
- 1h: commodity avg `-0.0006` n `13`; crypto_alt avg `-0.0438` n `240`; crypto_major avg `-0.1765` n `8`; equity avg `0.0858` n `206`; fx avg `-0.001` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0067` n `21`; unknown avg `0.0667` n `1351`
- 4h: commodity avg `-0.0054` n `13`; crypto_alt avg `0.0466` n `240`; crypto_major avg `-0.239` n `8`; equity avg `0.3138` n `206`; fx avg `-0.0033` n `6`; index avg `0.003` n `27`; metal avg `-0.002` n `21`; unknown avg `2.1265` n `1243`
- 24h: commodity avg `-0.0698` n `13`; crypto_alt avg `-0.8459` n `240`; crypto_major avg `-1.4534` n `8`; equity avg `0.14` n `203`; fx avg `0.019` n `6`; index avg `-0.0089` n `27`; metal avg `-0.0343` n `21`; unknown avg `106.0876` n `1041`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0971`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
