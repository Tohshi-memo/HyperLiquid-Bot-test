# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T21:52:39.185036+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.64` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.001` n `13`; crypto_alt avg `-0.1149` n `240`; crypto_major avg `-0.2417` n `8`; equity avg `-0.0014` n `206`; fx avg `0.003` n `6`; index avg `0.0023` n `27`; metal avg `0.0019` n `21`; unknown avg `1.1055` n `1382`
- 1h: commodity avg `-0.0946` n `13`; crypto_alt avg `0.0253` n `240`; crypto_major avg `-0.0365` n `8`; equity avg `0.0684` n `206`; fx avg `0.0127` n `6`; index avg `0.005` n `27`; metal avg `-0.0148` n `21`; unknown avg `1.2207` n `1202`
- 4h: commodity avg `0.0458` n `13`; crypto_alt avg `0.4255` n `240`; crypto_major avg `0.2209` n `8`; equity avg `0.8761` n `206`; fx avg `0.0351` n `6`; index avg `0.0792` n `27`; metal avg `0.1015` n `21`; unknown avg `1.6582` n `1184`
- 24h: commodity avg `-0.8557` n `13`; crypto_alt avg `-2.5585` n `240`; crypto_major avg `-2.0645` n `8`; equity avg `-0.9925` n `206`; fx avg `0.0682` n `6`; index avg `-0.0585` n `27`; metal avg `-0.4347` n `21`; unknown avg `11.7854` n `935`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1366`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1055`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1028`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.099`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0985`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
