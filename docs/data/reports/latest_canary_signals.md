# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T03:07:23.992689+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.6489` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.626` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.2745` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0084` n `13`; crypto_alt avg `0.1315` n `240`; crypto_major avg `0.3556` n `8`; equity avg `0.0679` n `169`; fx avg `0.0005` n `6`; index avg `0.0116` n `27`; metal avg `0.0143` n `21`; unknown avg `2.0695` n `1255`
- 1h: commodity avg `0.0087` n `13`; crypto_alt avg `0.0741` n `240`; crypto_major avg `0.4511` n `8`; equity avg `0.0545` n `169`; fx avg `0.0014` n `6`; index avg `0.0093` n `27`; metal avg `0.0011` n `21`; unknown avg `1.9879` n `1249`
- 4h: commodity avg `0.0425` n `13`; crypto_alt avg `1.1999` n `240`; crypto_major avg `2.6685` n `8`; equity avg `0.394` n `169`; fx avg `-0.0007` n `6`; index avg `-0.052` n `27`; metal avg `0.0196` n `21`; unknown avg `2.7563` n `1233`
- 24h: commodity avg `0.0877` n `13`; crypto_alt avg `2.0718` n `240`; crypto_major avg `2.0259` n `8`; equity avg `0.3647` n `169`; fx avg `0.0043` n `6`; index avg `-0.0569` n `27`; metal avg `-0.0467` n `21`; unknown avg `251.3153` n `1042`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1253`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1058`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0977`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0684`, n `668`, weak_sample_signal
