# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T08:52:26.277933+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0136` n `13`; crypto_alt avg `0.0519` n `239`; crypto_major avg `0.0278` n `8`; equity avg `-0.0566` n `168`; fx avg `-0.0023` n `6`; index avg `-0.0` n `27`; metal avg `0.003` n `20`; unknown avg `1.3808` n `1264`
- 1h: commodity avg `-0.0405` n `13`; crypto_alt avg `-0.4913` n `239`; crypto_major avg `-0.9022` n `8`; equity avg `-0.3783` n `168`; fx avg `-0.0036` n `6`; index avg `-0.032` n `27`; metal avg `-0.0517` n `20`; unknown avg `1.1156` n `1230`
- 4h: commodity avg `-0.0739` n `13`; crypto_alt avg `-0.8303` n `239`; crypto_major avg `-0.6215` n `8`; equity avg `-0.2286` n `168`; fx avg `0.0033` n `6`; index avg `-0.0093` n `27`; metal avg `-0.0754` n `20`; unknown avg `0.7905` n `1206`
- 24h: commodity avg `0.0366` n `13`; crypto_alt avg `-2.6284` n `239`; crypto_major avg `-1.2029` n `8`; equity avg `0.2061` n `168`; fx avg `0.0056` n `6`; index avg `0.0461` n `27`; metal avg `-0.03` n `20`; unknown avg `333.4913` n `1061`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1549`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1309`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1263`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.063`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0582`, n `668`, weak_sample_signal
