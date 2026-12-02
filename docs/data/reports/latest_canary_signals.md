# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T09:22:29.387069+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0683` n `13`; crypto_alt avg `-0.0428` n `240`; crypto_major avg `-0.0025` n `8`; equity avg `0.1408` n `168`; fx avg `0.0103` n `6`; index avg `0.0062` n `27`; metal avg `0.0125` n `21`; unknown avg `0.0535` n `1263`
- 1h: commodity avg `-0.0586` n `13`; crypto_alt avg `-0.259` n `240`; crypto_major avg `-0.5004` n `8`; equity avg `-0.0035` n `168`; fx avg `0.0463` n `6`; index avg `-0.0054` n `27`; metal avg `0.05` n `21`; unknown avg `209.3344` n `1261`
- 4h: commodity avg `0.1141` n `13`; crypto_alt avg `0.2132` n `240`; crypto_major avg `-0.0869` n `8`; equity avg `-0.0055` n `168`; fx avg `0.1086` n `6`; index avg `0.0003` n `27`; metal avg `0.12` n `21`; unknown avg `174.6397` n `1210`
- 24h: commodity avg `1.2273` n `13`; crypto_alt avg `-0.7207` n `240`; crypto_major avg `-0.9663` n `8`; equity avg `0.3892` n `168`; fx avg `0.0288` n `6`; index avg `0.0556` n `27`; metal avg `-0.0838` n `21`; unknown avg `184.0373` n `1104`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.094`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0623`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0591`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0579`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0552`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0541`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0536`, n `668`, weak_sample_signal
