# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T08:52:33.092942+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0245` n `13`; crypto_alt avg `-0.1118` n `239`; crypto_major avg `-0.0579` n `8`; equity avg `0.0701` n `168`; fx avg `-0.0035` n `6`; index avg `0.0035` n `27`; metal avg `-0.0293` n `21`; unknown avg `0.0784` n `1265`
- 1h: commodity avg `-0.0016` n `13`; crypto_alt avg `-0.157` n `239`; crypto_major avg `-0.2357` n `8`; equity avg `-0.047` n `168`; fx avg `-0.0148` n `6`; index avg `-0.0104` n `27`; metal avg `-0.096` n `21`; unknown avg `-0.1747` n `1203`
- 4h: commodity avg `-0.0715` n `13`; crypto_alt avg `-0.1482` n `239`; crypto_major avg `-0.6355` n `8`; equity avg `0.3272` n `168`; fx avg `-0.0349` n `6`; index avg `0.0804` n `27`; metal avg `-0.2376` n `21`; unknown avg `1.6195` n `1183`
- 24h: commodity avg `0.1551` n `13`; crypto_alt avg `1.5846` n `239`; crypto_major avg `2.3004` n `8`; equity avg `2.5615` n `168`; fx avg `-0.1251` n `6`; index avg `0.3596` n `27`; metal avg `-0.0327` n `20`; unknown avg `192.462` n `936`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1434`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1329`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.115`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0666`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.064`, n `668`, weak_sample_signal
