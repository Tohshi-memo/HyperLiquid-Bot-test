# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T11:37:38.810676+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1141` n `13`; crypto_alt avg `0.1402` n `240`; crypto_major avg `0.1704` n `8`; equity avg `0.0716` n `206`; fx avg `0.0168` n `6`; index avg `0.0108` n `27`; metal avg `0.1172` n `21`; unknown avg `3.6339` n `1409`
- 1h: commodity avg `-0.2063` n `13`; crypto_alt avg `-0.3575` n `240`; crypto_major avg `-0.4453` n `8`; equity avg `-0.0554` n `206`; fx avg `0.0337` n `6`; index avg `-0.0053` n `27`; metal avg `0.013` n `21`; unknown avg `1.1243` n `1383`
- 4h: commodity avg `-0.1508` n `13`; crypto_alt avg `-0.3519` n `240`; crypto_major avg `-1.0011` n `8`; equity avg `-0.4971` n `206`; fx avg `0.0669` n `6`; index avg `-0.0528` n `27`; metal avg `0.0256` n `21`; unknown avg `5.9769` n `1326`
- 24h: commodity avg `-0.6681` n `13`; crypto_alt avg `1.0445` n `240`; crypto_major avg `-0.1463` n `8`; equity avg `1.184` n `206`; fx avg `-0.0554` n `6`; index avg `0.1279` n `27`; metal avg `0.431` n `21`; unknown avg `0.8407` n `1100`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1305`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1227`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1115`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0869`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0812`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
