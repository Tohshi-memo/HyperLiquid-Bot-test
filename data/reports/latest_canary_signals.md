# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T07:37:32.356184+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0058` n `13`; crypto_alt avg `-0.2083` n `240`; crypto_major avg `-0.16` n `8`; equity avg `-0.018` n `198`; fx avg `0.0014` n `6`; index avg `-0.0033` n `27`; metal avg `-0.0042` n `21`; unknown avg `1.7549` n `1376`
- 1h: commodity avg `0.0066` n `13`; crypto_alt avg `-0.3923` n `240`; crypto_major avg `-0.0428` n `8`; equity avg `-0.0118` n `198`; fx avg `-0.0004` n `6`; index avg `-0.0004` n `27`; metal avg `0.0003` n `21`; unknown avg `1.6158` n `1356`
- 4h: commodity avg `0.0097` n `13`; crypto_alt avg `-0.7593` n `240`; crypto_major avg `-0.7286` n `8`; equity avg `-0.0544` n `198`; fx avg `-0.0095` n `6`; index avg `-0.0135` n `27`; metal avg `-0.0073` n `21`; unknown avg `0.0352` n `1320`
- 24h: commodity avg `0.051` n `13`; crypto_alt avg `-0.7689` n `240`; crypto_major avg `-1.3779` n `8`; equity avg `-0.1795` n `198`; fx avg `0.0084` n `6`; index avg `-0.0183` n `27`; metal avg `0.0294` n `21`; unknown avg `231.3681` n `1062`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1189`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
