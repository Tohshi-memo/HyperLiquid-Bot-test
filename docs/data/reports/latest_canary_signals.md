# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T15:07:43.234175+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0871` n `13`; crypto_alt avg `-0.4991` n `240`; crypto_major avg `-0.4217` n `8`; equity avg `-0.0793` n `206`; fx avg `0.0049` n `6`; index avg `-0.0008` n `27`; metal avg `-0.056` n `21`; unknown avg `1.0358` n `1382`
- 1h: commodity avg `0.1821` n `13`; crypto_alt avg `-0.1901` n `240`; crypto_major avg `-0.0279` n `8`; equity avg `-0.0606` n `206`; fx avg `-0.0168` n `6`; index avg `-0.0102` n `27`; metal avg `-0.1208` n `21`; unknown avg `1.427` n `1382`
- 4h: commodity avg `0.1218` n `13`; crypto_alt avg `-0.0934` n `240`; crypto_major avg `-0.1569` n `8`; equity avg `0.01` n `206`; fx avg `-0.0256` n `6`; index avg `-0.0157` n `27`; metal avg `-0.2359` n `21`; unknown avg `2.2607` n `1367`
- 24h: commodity avg `0.0605` n `13`; crypto_alt avg `0.7` n `240`; crypto_major avg `-0.5522` n `8`; equity avg `0.7183` n `206`; fx avg `-0.0726` n `6`; index avg `0.0537` n `27`; metal avg `0.1635` n `21`; unknown avg `147.2431` n `1102`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1322`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1317`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.115`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.113`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1003`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0768`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
