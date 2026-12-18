# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T02:52:27.043166+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.2962` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.2336` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.2044` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.3604` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0118` n `13`; crypto_alt avg `0.0243` n `240`; crypto_major avg `-0.0424` n `8`; equity avg `0.0757` n `170`; fx avg `0.008` n `6`; index avg `0.0156` n `27`; metal avg `0.069` n `21`; unknown avg `3.8512` n `1279`
- 1h: commodity avg `-0.0252` n `13`; crypto_alt avg `-0.9572` n `240`; crypto_major avg `-1.3946` n `8`; equity avg `-0.4878` n `170`; fx avg `0.0184` n `6`; index avg `-0.0342` n `27`; metal avg `-0.2027` n `21`; unknown avg `6.8471` n `1261`
- 4h: commodity avg `-0.0488` n `13`; crypto_alt avg `-1.1297` n `240`; crypto_major avg `-2.345` n `8`; equity avg `-0.8857` n `170`; fx avg `0.0036` n `6`; index avg `-0.1406` n `27`; metal avg `-0.1114` n `21`; unknown avg `1.9552` n `1235`
- 24h: commodity avg `-0.0284` n `13`; crypto_alt avg `2.254` n `240`; crypto_major avg `0.1578` n `8`; equity avg `1.8711` n `170`; fx avg `-0.0534` n `6`; index avg `0.2151` n `27`; metal avg `0.3008` n `21`; unknown avg `285.2135` n `1098`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1629`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1584`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1445`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1407`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1347`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1107`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
