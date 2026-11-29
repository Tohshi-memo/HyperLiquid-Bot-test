# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T15:52:25.491871+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.0117` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `1.8593` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0068` n `13`; crypto_alt avg `-0.0116` n `239`; crypto_major avg `-0.0144` n `8`; equity avg `-0.0072` n `168`; fx avg `0.0037` n `6`; index avg `0.0109` n `27`; metal avg `-0.0013` n `20`; unknown avg `-0.19` n `1267`
- 1h: commodity avg `-0.0079` n `13`; crypto_alt avg `0.1414` n `239`; crypto_major avg `0.2268` n `8`; equity avg `0.0019` n `168`; fx avg `-0.0039` n `6`; index avg `-0.0083` n `27`; metal avg `-0.0078` n `20`; unknown avg `-0.5453` n `1257`
- 4h: commodity avg `-0.0659` n `13`; crypto_alt avg `1.9063` n `239`; crypto_major avg `1.9458` n `8`; equity avg `1.0308` n `168`; fx avg `0.0279` n `6`; index avg `0.1161` n `27`; metal avg `0.0865` n `20`; unknown avg `0.1716` n `1240`
- 24h: commodity avg `0.0447` n `13`; crypto_alt avg `0.1219` n `239`; crypto_major avg `1.165` n `8`; equity avg `1.6298` n `168`; fx avg `0.0205` n `6`; index avg `0.1918` n `27`; metal avg `0.0632` n `20`; unknown avg `47.4913` n `1067`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1567`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1337`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.129`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0767`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0627`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0622`, n `668`, weak_sample_signal
