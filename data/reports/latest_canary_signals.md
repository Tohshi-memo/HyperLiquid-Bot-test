# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T00:22:38.531700+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.2671` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.1833` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `1.7275` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0207` n `13`; crypto_alt avg `-0.384` n `239`; crypto_major avg `-0.2754` n `8`; equity avg `-0.368` n `168`; fx avg `-0.0151` n `6`; index avg `-0.0794` n `27`; metal avg `-0.0288` n `21`; unknown avg `0.1001` n `1249`
- 1h: commodity avg `-0.0243` n `13`; crypto_alt avg `-0.5864` n `239`; crypto_major avg `-0.4931` n `8`; equity avg `-0.3552` n `168`; fx avg `-0.0249` n `6`; index avg `-0.054` n `27`; metal avg `-0.1461` n `21`; unknown avg `171.5871` n `1227`
- 4h: commodity avg `-0.0392` n `13`; crypto_alt avg `1.6089` n `239`; crypto_major avg `2.1441` n `8`; equity avg `0.4166` n `168`; fx avg `-0.0207` n `6`; index avg `-0.0125` n `27`; metal avg `-0.123` n `21`; unknown avg `184.4932` n `1183`
- 24h: commodity avg `-0.319` n `13`; crypto_alt avg `0.932` n `239`; crypto_major avg `0.6522` n `8`; equity avg `2.296` n `168`; fx avg `-0.2996` n `6`; index avg `0.2205` n `27`; metal avg `-0.6418` n `21`; unknown avg `107.6825` n `1067`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.062`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0546`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0505`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0447`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0424`, n `668`, weak_sample_signal
