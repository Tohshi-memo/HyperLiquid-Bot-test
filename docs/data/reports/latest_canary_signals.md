# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T08:37:25.423905+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.0609` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0066` n `13`; crypto_alt avg `0.5` n `239`; crypto_major avg `0.3378` n `8`; equity avg `0.0642` n `168`; fx avg `-0.0037` n `6`; index avg `-0.0093` n `27`; metal avg `-0.005` n `20`; unknown avg `-0.0091` n `1258`
- 1h: commodity avg `-0.0322` n `13`; crypto_alt avg `-0.5943` n `239`; crypto_major avg `-1.104` n `8`; equity avg `-0.4187` n `168`; fx avg `0.0098` n `6`; index avg `-0.0431` n `27`; metal avg `-0.0713` n `20`; unknown avg `0.7347` n `1236`
- 4h: commodity avg `-0.0538` n `13`; crypto_alt avg `-0.8273` n `239`; crypto_major avg `-0.5548` n `8`; equity avg `-0.1353` n `168`; fx avg `0.0056` n `6`; index avg `-0.0035` n `27`; metal avg `-0.0715` n `20`; unknown avg `0.4904` n `1204`
- 24h: commodity avg `0.0488` n `13`; crypto_alt avg `-2.6263` n `239`; crypto_major avg `-1.2803` n `8`; equity avg `0.2651` n `168`; fx avg `0.01` n `6`; index avg `0.0473` n `27`; metal avg `-0.0379` n `20`; unknown avg `331.6512` n `1063`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1552`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1309`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1275`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1176`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0545`, n `668`, weak_sample_signal
