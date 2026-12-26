# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T07:07:39.253054+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0014` n `13`; crypto_alt avg `-0.067` n `240`; crypto_major avg `-0.0509` n `8`; equity avg `0.0126` n `198`; fx avg `0.0007` n `6`; index avg `0.0025` n `27`; metal avg `-0.001` n `21`; unknown avg `0.1851` n `1350`
- 1h: commodity avg `-0.0049` n `13`; crypto_alt avg `-0.002` n `240`; crypto_major avg `-0.094` n `8`; equity avg `0.021` n `198`; fx avg `-0.0012` n `6`; index avg `-0.0035` n `27`; metal avg `-0.0035` n `21`; unknown avg `-0.2291` n `1336`
- 4h: commodity avg `0.012` n `13`; crypto_alt avg `-0.4819` n `240`; crypto_major avg `-0.7643` n `8`; equity avg `-0.0122` n `198`; fx avg `-0.0072` n `6`; index avg `-0.0114` n `27`; metal avg `-0.0102` n `21`; unknown avg `-0.349` n `1320`
- 24h: commodity avg `0.0654` n `13`; crypto_alt avg `-0.5126` n `240`; crypto_major avg `-1.7833` n `8`; equity avg `-0.2982` n `198`; fx avg `0.011` n `6`; index avg `-0.0272` n `27`; metal avg `0.0263` n `21`; unknown avg `231.2222` n `1062`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
