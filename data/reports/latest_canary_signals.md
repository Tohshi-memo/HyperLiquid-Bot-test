# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T07:37:26.663706+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0065` n `13`; crypto_alt avg `0.0379` n `239`; crypto_major avg `0.0998` n `8`; equity avg `0.0276` n `168`; fx avg `-0.0033` n `6`; index avg `0.0017` n `27`; metal avg `0.0063` n `20`; unknown avg `-0.0957` n `1266`
- 1h: commodity avg `-0.0023` n `13`; crypto_alt avg `-0.1059` n `239`; crypto_major avg `0.0451` n `8`; equity avg `0.0029` n `168`; fx avg `-0.0004` n `6`; index avg `0.002` n `27`; metal avg `-0.0113` n `20`; unknown avg `0.5396` n `1260`
- 4h: commodity avg `-0.0163` n `13`; crypto_alt avg `-0.2107` n `239`; crypto_major avg `0.4398` n `8`; equity avg `0.3344` n `168`; fx avg `-0.0098` n `6`; index avg `0.0415` n `27`; metal avg `0.0129` n `20`; unknown avg `0.7135` n `1218`
- 24h: commodity avg `0.0701` n `13`; crypto_alt avg `-2.294` n `239`; crypto_major avg `-0.4206` n `8`; equity avg `0.5855` n `168`; fx avg `0.0009` n `6`; index avg `0.0821` n `27`; metal avg `0.0255` n `20`; unknown avg `333.5064` n `1059`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1433`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1367`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1318`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0684`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.06`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
