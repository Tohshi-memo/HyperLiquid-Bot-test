# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T06:37:32.733004+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0209` n `13`; crypto_alt avg `-0.1494` n `240`; crypto_major avg `-0.2089` n `8`; equity avg `-0.0264` n `196`; fx avg `0.0045` n `6`; index avg `-0.0126` n `27`; metal avg `-0.0703` n `21`; unknown avg `0.2009` n `1368`
- 1h: commodity avg `-0.0819` n `13`; crypto_alt avg `0.2309` n `240`; crypto_major avg `0.2797` n `8`; equity avg `-0.0582` n `196`; fx avg `0.0205` n `6`; index avg `-0.0283` n `27`; metal avg `0.1023` n `21`; unknown avg `1.8433` n `1326`
- 4h: commodity avg `-0.1413` n `13`; crypto_alt avg `0.409` n `240`; crypto_major avg `0.8736` n `8`; equity avg `0.3224` n `196`; fx avg `0.0131` n `6`; index avg `0.0161` n `27`; metal avg `0.3608` n `21`; unknown avg `5.4398` n `1289`
- 24h: commodity avg `-0.7525` n `13`; crypto_alt avg `1.7302` n `240`; crypto_major avg `1.9131` n `8`; equity avg `2.2517` n `196`; fx avg `0.0056` n `6`; index avg `0.1913` n `27`; metal avg `0.9689` n `21`; unknown avg `5.5474` n `1076`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1297`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1213`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
