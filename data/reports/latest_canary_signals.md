# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T03:52:33.593274+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.2211` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.1295` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.1103` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `-0.0131` n `13`; crypto_alt avg `0.0681` n `240`; crypto_major avg `0.0107` n `8`; equity avg `0.0584` n `188`; fx avg `-0.0088` n `6`; index avg `0.0134` n `27`; metal avg `-0.0183` n `21`; unknown avg `0.093` n `1372`
- 1h: commodity avg `-0.0554` n `13`; crypto_alt avg `-0.0227` n `240`; crypto_major avg `-0.2723` n `8`; equity avg `-0.2185` n `188`; fx avg `-0.0068` n `6`; index avg `-0.0084` n `27`; metal avg `-0.15` n `21`; unknown avg `0.4406` n `1354`
- 4h: commodity avg `-0.1739` n `13`; crypto_alt avg `-1.7178` n `240`; crypto_major avg `-2.2842` n `8`; equity avg `-0.9396` n `188`; fx avg `-0.0288` n `6`; index avg `-0.0631` n `27`; metal avg `-0.1547` n `21`; unknown avg `2.558` n `1338`
- 24h: commodity avg `0.5245` n `13`; crypto_alt avg `0.2431` n `240`; crypto_major avg `1.1474` n `8`; equity avg `-2.391` n `188`; fx avg `0.0052` n `6`; index avg `-0.1636` n `27`; metal avg `-0.2057` n `21`; unknown avg `2.8464` n `1020`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1143`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1126`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0581`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0549`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0545`, n `668`, weak_sample_signal
