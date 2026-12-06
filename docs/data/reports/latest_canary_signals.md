# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T11:07:33.776137+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.6672` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.6155` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.9785` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0003` n `13`; crypto_alt avg `0.1414` n `240`; crypto_major avg `0.3225` n `8`; equity avg `0.2183` n `169`; fx avg `-0.0102` n `6`; index avg `0.0205` n `27`; metal avg `0.0105` n `21`; unknown avg `20.1473` n `1251`
- 1h: commodity avg `-0.0113` n `13`; crypto_alt avg `0.7382` n `240`; crypto_major avg `0.6643` n `8`; equity avg `0.3623` n `169`; fx avg `-0.0137` n `6`; index avg `0.0346` n `27`; metal avg `0.0016` n `21`; unknown avg `39.7278` n `1251`
- 4h: commodity avg `0.0055` n `13`; crypto_alt avg `2.1685` n `240`; crypto_major avg `2.6727` n `8`; equity avg `0.6942` n `169`; fx avg `-0.0207` n `6`; index avg `0.0523` n `27`; metal avg `0.0572` n `21`; unknown avg `262.1086` n `1157`
- 24h: commodity avg `0.0429` n `13`; crypto_alt avg `3.397` n `240`; crypto_major avg `3.7408` n `8`; equity avg `0.9844` n `169`; fx avg `0.0499` n `6`; index avg `-0.0165` n `27`; metal avg `0.0571` n `21`; unknown avg `69.673` n `1073`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1371`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1024`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0767`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
