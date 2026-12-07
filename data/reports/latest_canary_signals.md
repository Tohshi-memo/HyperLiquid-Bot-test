# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T05:07:27.584509+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.3179` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.5025` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0071` n `13`; crypto_alt avg `0.2006` n `240`; crypto_major avg `0.1283` n `8`; equity avg `-0.0157` n `169`; fx avg `-0.0045` n `6`; index avg `-0.0086` n `27`; metal avg `-0.0014` n `21`; unknown avg `6.9689` n `1252`
- 1h: commodity avg `0.017` n `13`; crypto_alt avg `0.6457` n `240`; crypto_major avg `0.7504` n `8`; equity avg `-0.1446` n `169`; fx avg `-0.0034` n `6`; index avg `-0.0188` n `27`; metal avg `-0.0597` n `21`; unknown avg `18.0538` n `1252`
- 4h: commodity avg `0.3446` n `13`; crypto_alt avg `1.705` n `240`; crypto_major avg `2.2248` n `8`; equity avg `0.7223` n `169`; fx avg `-0.0388` n `6`; index avg `0.1343` n `27`; metal avg `-0.0931` n `21`; unknown avg `34.5814` n `1231`
- 24h: commodity avg `0.2302` n `13`; crypto_alt avg `5.1355` n `240`; crypto_major avg `5.5904` n `8`; equity avg `0.0556` n `169`; fx avg `-0.0833` n `6`; index avg `0.0437` n `27`; metal avg `0.0218` n `21`; unknown avg `312.6387` n `1019`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1555`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0929`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0878`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
