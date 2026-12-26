# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T08:37:32.134820+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0349` n `13`; crypto_alt avg `0.0345` n `240`; crypto_major avg `-0.0573` n `8`; equity avg `-0.007` n `198`; fx avg `-0.0005` n `6`; index avg `0.0` n `27`; metal avg `0.0009` n `21`; unknown avg `-0.1216` n `1374`
- 1h: commodity avg `-0.0343` n `13`; crypto_alt avg `-0.0016` n `240`; crypto_major avg `0.2007` n `8`; equity avg `0.0503` n `198`; fx avg `0.0031` n `6`; index avg `0.0031` n `27`; metal avg `0.0115` n `21`; unknown avg `-0.1115` n `1286`
- 4h: commodity avg `-0.0223` n `13`; crypto_alt avg `-0.1141` n `240`; crypto_major avg `0.3221` n `8`; equity avg `0.0898` n `198`; fx avg `-0.0058` n `6`; index avg `0.0004` n `27`; metal avg `0.0098` n `21`; unknown avg `-0.5574` n `1264`
- 24h: commodity avg `0.0165` n `13`; crypto_alt avg `-1.1295` n `240`; crypto_major avg `-1.5393` n `8`; equity avg `-0.208` n `198`; fx avg `-0.0029` n `6`; index avg `-0.0202` n `27`; metal avg `0.0277` n `21`; unknown avg `9.0335` n `1034`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
