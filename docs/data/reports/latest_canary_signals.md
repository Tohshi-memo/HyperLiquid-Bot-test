# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T15:37:28.060597+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.6037` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.5967` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `1.665` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0068` n `13`; crypto_alt avg `0.3841` n `240`; crypto_major avg `0.5423` n `8`; equity avg `0.0492` n `169`; fx avg `0.0069` n `6`; index avg `0.0056` n `27`; metal avg `-0.0016` n `21`; unknown avg `21.3219` n `1271`
- 1h: commodity avg `0.0185` n `13`; crypto_alt avg `0.4896` n `240`; crypto_major avg `0.5645` n `8`; equity avg `0.1096` n `169`; fx avg `0.0025` n `6`; index avg `0.0198` n `27`; metal avg `0.0364` n `21`; unknown avg `305.1364` n `1261`
- 4h: commodity avg `0.0742` n `13`; crypto_alt avg `2.0431` n `240`; crypto_major avg `2.6709` n `8`; equity avg `1.0059` n `169`; fx avg `0.0175` n `6`; index avg `0.1316` n `27`; metal avg `0.0672` n `21`; unknown avg `1.7539` n `1239`
- 24h: commodity avg `0.1488` n `13`; crypto_alt avg `8.9706` n `240`; crypto_major avg `9.8599` n `8`; equity avg `2.281` n `169`; fx avg `0.0467` n `6`; index avg `0.1474` n `27`; metal avg `0.1463` n `21`; unknown avg `69.7731` n `1077`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1514`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1278`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0995`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
