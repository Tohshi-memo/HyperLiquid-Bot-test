# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T15:07:28.167332+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.5864` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_commodity_crypto_divergence: score `-2.0591` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `1.7889` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.6841` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.1958` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0062` n `13`; crypto_alt avg `-0.1182` n `240`; crypto_major avg `-0.2626` n `8`; equity avg `0.5567` n `169`; fx avg `0.0015` n `6`; index avg `0.0573` n `27`; metal avg `-0.0542` n `21`; unknown avg `0.017` n `1267`
- 1h: commodity avg `-0.0772` n `13`; crypto_alt avg `-0.8084` n `240`; crypto_major avg `-1.2219` n `8`; equity avg `-0.0457` n `169`; fx avg `0.0026` n `6`; index avg `-0.0261` n `27`; metal avg `-0.1066` n `21`; unknown avg `-0.0202` n `1267`
- 4h: commodity avg `0.3136` n `13`; crypto_alt avg `-0.9588` n `240`; crypto_major avg `-1.7455` n `8`; equity avg `0.8409` n `169`; fx avg `-0.0417` n `6`; index avg `0.0434` n `27`; metal avg `-0.0614` n `21`; unknown avg `0.228` n `1252`
- 24h: commodity avg `0.364` n `13`; crypto_alt avg `-0.5508` n `240`; crypto_major avg `-2.2896` n `8`; equity avg `1.3473` n `169`; fx avg `0.0258` n `6`; index avg `-0.0126` n `27`; metal avg `-0.5251` n `21`; unknown avg `44.698` n `1146`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1275`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0989`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0694`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0635`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0514`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0488`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0472`, n `668`, weak_sample_signal
