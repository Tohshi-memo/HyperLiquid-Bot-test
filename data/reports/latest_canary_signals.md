# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T16:22:40.892729+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.7084` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.2507` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.9918` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-1.6717` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.1379` n `13`; crypto_alt avg `0.1159` n `240`; crypto_major avg `0.112` n `8`; equity avg `0.16` n `169`; fx avg `-0.0229` n `6`; index avg `0.0214` n `27`; metal avg `-0.0669` n `21`; unknown avg `0.1455` n `1281`
- 1h: commodity avg `0.153` n `13`; crypto_alt avg `-0.4083` n `240`; crypto_major avg `-0.5452` n `8`; equity avg `-1.0324` n `169`; fx avg `-0.0431` n `6`; index avg `-0.0966` n `27`; metal avg `-0.1504` n `21`; unknown avg `4.1562` n `1255`
- 4h: commodity avg `0.3962` n `13`; crypto_alt avg `-1.3146` n `240`; crypto_major avg `-2.3122` n `8`; equity avg `-0.6405` n `169`; fx avg `0.0139` n `6`; index avg `-0.0615` n `27`; metal avg `-0.3204` n `21`; unknown avg `0.3955` n `1255`
- 24h: commodity avg `0.7932` n `13`; crypto_alt avg `-1.4395` n `240`; crypto_major avg `-3.1367` n `8`; equity avg `-0.484` n `169`; fx avg `-0.0206` n `6`; index avg `-0.1087` n `27`; metal avg `-0.7166` n `21`; unknown avg `1.2476` n `1146`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1578`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1395`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0755`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0606`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0564`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0493`, n `668`, weak_sample_signal
