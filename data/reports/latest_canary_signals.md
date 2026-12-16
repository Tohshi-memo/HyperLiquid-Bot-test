# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T15:22:44.762584+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.6342` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_commodity_crypto_divergence: score `-2.25` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.041` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.8715` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0038` n `13`; crypto_alt avg `-0.2052` n `240`; crypto_major avg `0.0167` n `8`; equity avg `-0.073` n `169`; fx avg `0.0123` n `6`; index avg `0.0234` n `27`; metal avg `-0.0274` n `21`; unknown avg `0.1318` n `1281`
- 1h: commodity avg `-0.0331` n `13`; crypto_alt avg `-0.4483` n `240`; crypto_major avg `-0.4078` n `8`; equity avg `-0.1838` n `169`; fx avg `0.0235` n `6`; index avg `-0.0106` n `27`; metal avg `-0.1428` n `21`; unknown avg `-0.0165` n `1267`
- 4h: commodity avg `0.2588` n `13`; crypto_alt avg `-1.1826` n `240`; crypto_major avg `-1.9912` n `8`; equity avg `0.643` n `169`; fx avg `-0.0114` n `6`; index avg `0.0498` n `27`; metal avg `-0.1197` n `21`; unknown avg `0.4902` n `1252`
- 24h: commodity avg `0.3948` n `13`; crypto_alt avg `-0.7588` n `240`; crypto_major avg `-2.3743` n `8`; equity avg `1.1724` n `169`; fx avg `0.0403` n `6`; index avg `0.0131` n `27`; metal avg `-0.5037` n `21`; unknown avg `44.7721` n `1146`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.132`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1049`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0661`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0647`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0517`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0488`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0483`, n `668`, weak_sample_signal
