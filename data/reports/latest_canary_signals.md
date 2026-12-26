# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T10:07:41.689416+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0008` n `13`; crypto_alt avg `-0.1529` n `240`; crypto_major avg `-0.1465` n `8`; equity avg `-0.0171` n `198`; fx avg `0.0004` n `6`; index avg `-0.0016` n `27`; metal avg `-0.0012` n `21`; unknown avg `1.8026` n `1356`
- 1h: commodity avg `-0.0063` n `13`; crypto_alt avg `-0.3538` n `240`; crypto_major avg `-0.4512` n `8`; equity avg `-0.076` n `198`; fx avg `-0.003` n `6`; index avg `-0.002` n `27`; metal avg `-0.0045` n `21`; unknown avg `9.9824` n `1350`
- 4h: commodity avg `-0.057` n `13`; crypto_alt avg `-0.5994` n `240`; crypto_major avg `-0.2271` n `8`; equity avg `-0.0061` n `198`; fx avg `-0.0038` n `6`; index avg `-0.0034` n `27`; metal avg `0.0104` n `21`; unknown avg `256.1471` n `1260`
- 24h: commodity avg `0.0648` n `13`; crypto_alt avg `-1.7989` n `240`; crypto_major avg `-2.3647` n `8`; equity avg `-0.1962` n `198`; fx avg `0.0009` n `6`; index avg `-0.0097` n `27`; metal avg `0.0232` n `21`; unknown avg `307.0308` n `1042`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1175`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0894`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0697`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
