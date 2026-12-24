# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T10:07:33.496052+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0032` n `13`; crypto_alt avg `0.0801` n `240`; crypto_major avg `-0.0862` n `8`; equity avg `0.0435` n `198`; fx avg `0.0048` n `6`; index avg `0.0023` n `27`; metal avg `-0.0099` n `21`; unknown avg `161.5103` n `1348`
- 1h: commodity avg `0.0173` n `13`; crypto_alt avg `0.3456` n `240`; crypto_major avg `0.1551` n `8`; equity avg `0.1706` n `198`; fx avg `0.0155` n `6`; index avg `0.0254` n `27`; metal avg `-0.0664` n `21`; unknown avg `143.9088` n `1352`
- 4h: commodity avg `-0.1097` n `13`; crypto_alt avg `1.269` n `240`; crypto_major avg `0.9581` n `8`; equity avg `0.4188` n `198`; fx avg `0.0015` n `6`; index avg `-0.0104` n `27`; metal avg `0.0122` n `21`; unknown avg `134.996` n `1290`
- 24h: commodity avg `-0.4049` n `13`; crypto_alt avg `2.198` n `240`; crypto_major avg `2.4519` n `8`; equity avg `2.0127` n `197`; fx avg `-0.0438` n `6`; index avg `0.1157` n `27`; metal avg `0.6471` n `21`; unknown avg `25.2317` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1374`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1228`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1019`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0781`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
