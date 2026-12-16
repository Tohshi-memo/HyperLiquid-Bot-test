# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T00:07:42.178751+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.1926` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.9022` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.8767` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.07` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0122` n `13`; crypto_alt avg `-0.1498` n `240`; crypto_major avg `-0.2177` n `8`; equity avg `-0.3061` n `169`; fx avg `0.0648` n `6`; index avg `-0.0827` n `27`; metal avg `-0.0649` n `21`; unknown avg `0.1126` n `1250`
- 1h: commodity avg `-0.0431` n `13`; crypto_alt avg `-0.8384` n `240`; crypto_major avg `-1.2501` n `8`; equity avg `-0.9584` n `169`; fx avg `0.0632` n `6`; index avg `-0.1801` n `27`; metal avg `-0.1442` n `21`; unknown avg `0.5588` n `1244`
- 4h: commodity avg `-0.0011` n `13`; crypto_alt avg `-1.2284` n `240`; crypto_major avg `-2.1937` n `8`; equity avg `-1.6106` n `169`; fx avg `0.0363` n `6`; index avg `-0.2915` n `27`; metal avg `-0.317` n `21`; unknown avg `2.7564` n `1212`
- 24h: commodity avg `-0.2417` n `13`; crypto_alt avg `-0.8127` n `240`; crypto_major avg `-1.3288` n `8`; equity avg `-1.7259` n `169`; fx avg `0.3021` n `6`; index avg `-0.4072` n `27`; metal avg `0.2516` n `21`; unknown avg `44.5745` n `1133`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1592`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1537`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1331`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1292`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1262`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1242`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1109`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0974`, n `668`, weak_sample_signal
