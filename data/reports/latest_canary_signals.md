# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T23:52:28.677239+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.1906` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.1836` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.1005` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0336` n `13`; crypto_alt avg `-0.0568` n `240`; crypto_major avg `0.0359` n `8`; equity avg `0.1725` n `169`; fx avg `-0.004` n `6`; index avg `-0.0008` n `27`; metal avg `0.0062` n `21`; unknown avg `0.2063` n `1279`
- 1h: commodity avg `0.0686` n `13`; crypto_alt avg `0.2687` n `240`; crypto_major avg `0.7006` n `8`; equity avg `0.4732` n `169`; fx avg `-0.0021` n `6`; index avg `0.0598` n `27`; metal avg `-0.0009` n `21`; unknown avg `0.5022` n `1257`
- 4h: commodity avg `-0.1143` n `13`; crypto_alt avg `-2.0502` n `240`; crypto_major avg `-2.2148` n `8`; equity avg `-0.8283` n `169`; fx avg `-0.0156` n `6`; index avg `-0.0242` n `27`; metal avg `-0.0312` n `21`; unknown avg `0.667` n `1201`
- 24h: commodity avg `-0.1811` n `13`; crypto_alt avg `-3.1475` n `240`; crypto_major avg `-3.2862` n `8`; equity avg `-1.7444` n `169`; fx avg `-0.1471` n `6`; index avg `-0.1204` n `27`; metal avg `-0.9598` n `21`; unknown avg `203.2075` n `985`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1735`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1429`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1251`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1172`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0989`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
