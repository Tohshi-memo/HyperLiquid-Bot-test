# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T17:52:29.647417+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.8219` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.564` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0288` n `13`; crypto_alt avg `0.1618` n `240`; crypto_major avg `-0.0268` n `8`; equity avg `0.17` n `169`; fx avg `-0.0061` n `6`; index avg `0.0265` n `27`; metal avg `0.0154` n `21`; unknown avg `0.991` n `1279`
- 1h: commodity avg `0.1544` n `13`; crypto_alt avg `-0.3338` n `240`; crypto_major avg `-0.1179` n `8`; equity avg `0.0462` n `169`; fx avg `-0.0119` n `6`; index avg `0.0315` n `27`; metal avg `-0.0076` n `21`; unknown avg `1.8075` n `1267`
- 4h: commodity avg `0.0574` n `13`; crypto_alt avg `-1.8338` n `240`; crypto_major avg `-1.8055` n `8`; equity avg `-0.435` n `169`; fx avg `-0.0438` n `6`; index avg `0.0164` n `27`; metal avg `-0.2415` n `21`; unknown avg `-0.6774` n `1255`
- 24h: commodity avg `0.831` n `13`; crypto_alt avg `-1.1271` n `240`; crypto_major avg `-3.0548` n `8`; equity avg `0.6722` n `169`; fx avg `-0.0435` n `6`; index avg `0.0918` n `27`; metal avg `-0.6549` n `21`; unknown avg `1.1078` n `1148`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1861`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1778`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.105`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0596`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0565`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0535`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0485`, n `668`, weak_sample_signal
