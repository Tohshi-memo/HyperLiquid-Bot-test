# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T14:52:33.068946+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0065` n `13`; crypto_alt avg `0.1559` n `240`; crypto_major avg `0.1296` n `8`; equity avg `0.2292` n `206`; fx avg `-0.0005` n `6`; index avg `0.0043` n `27`; metal avg `-0.0055` n `21`; unknown avg `2.2027` n `1510`
- 1h: commodity avg `-0.0123` n `13`; crypto_alt avg `0.3294` n `240`; crypto_major avg `0.2769` n `8`; equity avg `-0.3297` n `206`; fx avg `0.0104` n `6`; index avg `-0.0483` n `27`; metal avg `0.0985` n `21`; unknown avg `2.6786` n `1482`
- 4h: commodity avg `0.0317` n `13`; crypto_alt avg `0.543` n `240`; crypto_major avg `0.3923` n `8`; equity avg `-0.0707` n `206`; fx avg `0.0224` n `6`; index avg `-0.0211` n `27`; metal avg `0.1166` n `21`; unknown avg `1.2424` n `1462`
- 24h: commodity avg `-0.9672` n `13`; crypto_alt avg `2.165` n `240`; crypto_major avg `0.3836` n `8`; equity avg `-0.9612` n `206`; fx avg `-0.1685` n `6`; index avg `-0.057` n `27`; metal avg `-0.3542` n `21`; unknown avg `0.857` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1681`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.156`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1138`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
