# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T20:37:34.094331+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0105` n `13`; crypto_alt avg `0.0945` n `240`; crypto_major avg `0.1585` n `8`; equity avg `0.0273` n `206`; fx avg `0.0` n `6`; index avg `-0.0004` n `27`; metal avg `0.0054` n `21`; unknown avg `0.4264` n `1361`
- 1h: commodity avg `0.0254` n `13`; crypto_alt avg `0.1139` n `240`; crypto_major avg `0.0183` n `8`; equity avg `0.2609` n `206`; fx avg `-0.0094` n `6`; index avg `0.003` n `27`; metal avg `0.007` n `21`; unknown avg `0.3909` n `1327`
- 4h: commodity avg `0.0452` n `13`; crypto_alt avg `0.2147` n `240`; crypto_major avg `0.1425` n `8`; equity avg `0.1814` n `203`; fx avg `-0.0104` n `6`; index avg `0.0056` n `27`; metal avg `-0.0041` n `21`; unknown avg `0.2032` n `1279`
- 24h: commodity avg `-0.0744` n `13`; crypto_alt avg `-0.1554` n `240`; crypto_major avg `-0.2729` n `8`; equity avg `0.1385` n `203`; fx avg `0.0473` n `6`; index avg `-0.0023` n `27`; metal avg `-0.0162` n `21`; unknown avg `117.7601` n `983`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0779`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0749`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
