# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T12:22:26.061692+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.688` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.5582` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `2.5264` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0375` n `13`; crypto_alt avg `0.1143` n `240`; crypto_major avg `0.0689` n `8`; equity avg `0.0368` n `169`; fx avg `0.0157` n `6`; index avg `0.0041` n `27`; metal avg `0.0282` n `21`; unknown avg `0.0502` n `1278`
- 1h: commodity avg `0.0158` n `13`; crypto_alt avg `0.5105` n `240`; crypto_major avg `0.5998` n `8`; equity avg `0.3113` n `169`; fx avg `0.0209` n `6`; index avg `0.0432` n `27`; metal avg `0.0132` n `21`; unknown avg `0.0607` n `1252`
- 4h: commodity avg `-0.1715` n `13`; crypto_alt avg `1.8671` n `240`; crypto_major avg `2.5165` n `8`; equity avg `-0.0099` n `169`; fx avg `0.0188` n `6`; index avg `-0.0097` n `27`; metal avg `-0.0417` n `21`; unknown avg `0.8314` n `1212`
- 24h: commodity avg `-0.3561` n `13`; crypto_alt avg `-2.7789` n `240`; crypto_major avg `-2.7162` n `8`; equity avg `-1.2275` n `169`; fx avg `0.1139` n `6`; index avg `-0.1582` n `27`; metal avg `-0.1124` n `21`; unknown avg `0.1963` n `1117`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1597`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1393`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1177`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1131`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1071`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1008`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0992`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.095`, n `668`, weak_sample_signal
