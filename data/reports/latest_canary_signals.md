# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T12:37:54.292947+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0158` n `13`; crypto_alt avg `-0.0139` n `239`; crypto_major avg `-0.0426` n `8`; equity avg `-0.0121` n `168`; fx avg `-0.0051` n `6`; index avg `0.0023` n `27`; metal avg `-0.0037` n `20`; unknown avg `2.484` n `1266`
- 1h: commodity avg `-0.0424` n `13`; crypto_alt avg `0.5014` n `239`; crypto_major avg `0.0766` n `8`; equity avg `0.3221` n `168`; fx avg `-0.0017` n `6`; index avg `0.0514` n `27`; metal avg `-0.0034` n `20`; unknown avg `158.7293` n `1258`
- 4h: commodity avg `-0.0177` n `13`; crypto_alt avg `0.0402` n `239`; crypto_major avg `0.1304` n `8`; equity avg `0.2744` n `168`; fx avg `-0.0093` n `6`; index avg `0.0461` n `27`; metal avg `-0.0233` n `20`; unknown avg `258.2774` n `1164`
- 24h: commodity avg `0.071` n `13`; crypto_alt avg `-2.2499` n `239`; crypto_major avg `-0.8831` n `8`; equity avg `0.6051` n `168`; fx avg `-0.0092` n `6`; index avg `0.1021` n `27`; metal avg `-0.083` n `20`; unknown avg `46.8985` n `1075`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.149`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1223`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.11`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0655`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0646`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
