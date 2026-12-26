# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T15:52:34.807324+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0016` n `13`; crypto_alt avg `0.0846` n `240`; crypto_major avg `0.0554` n `8`; equity avg `0.0141` n `198`; fx avg `0.0005` n `6`; index avg `0.0004` n `27`; metal avg `-0.0026` n `21`; unknown avg `5.3155` n `1370`
- 1h: commodity avg `-0.0084` n `13`; crypto_alt avg `-0.0488` n `240`; crypto_major avg `-0.0549` n `8`; equity avg `0.007` n `198`; fx avg `0.0026` n `6`; index avg `-0.007` n `27`; metal avg `0.0022` n `21`; unknown avg `6.0328` n `1350`
- 4h: commodity avg `-0.0114` n `13`; crypto_alt avg `0.0023` n `240`; crypto_major avg `0.2031` n `8`; equity avg `0.0044` n `198`; fx avg `0.0174` n `6`; index avg `-0.0061` n `27`; metal avg `0.0137` n `21`; unknown avg `3.786` n `1336`
- 24h: commodity avg `-0.1403` n `13`; crypto_alt avg `0.0751` n `240`; crypto_major avg `-0.1234` n `8`; equity avg `0.0988` n `198`; fx avg `0.0451` n `6`; index avg `0.0041` n `27`; metal avg `-0.005` n `21`; unknown avg `111.6894` n `1042`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0656`, n `668`, weak_sample_signal
