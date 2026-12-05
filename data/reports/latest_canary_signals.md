# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T01:22:26.471990+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-7.2447` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-7.2105` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `7.1119` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-5.7516` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.2542` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0251` n `13`; crypto_alt avg `0.8471` n `240`; crypto_major avg `0.6899` n `8`; equity avg `0.2562` n `169`; fx avg `-0.0056` n `6`; index avg `0.0251` n `27`; metal avg `0.0188` n `21`; unknown avg `0.4889` n `1266`
- 1h: commodity avg `-0.0664` n `13`; crypto_alt avg `-0.7252` n `240`; crypto_major avg `-1.2592` n `8`; equity avg `-0.1163` n `169`; fx avg `-0.0008` n `6`; index avg `-0.005` n `27`; metal avg `0.0666` n `21`; unknown avg `22.7984` n `1254`
- 4h: commodity avg `-0.093` n `13`; crypto_alt avg `-8.6042` n `240`; crypto_major avg `-7.3035` n `8`; equity avg `-1.5519` n `169`; fx avg `-0.0097` n `6`; index avg `-0.1916` n `27`; metal avg `-0.0588` n `21`; unknown avg `342.3999` n `1204`
- 24h: commodity avg `-1.0001` n `13`; crypto_alt avg `-13.3723` n `240`; crypto_major avg `-13.6079` n `8`; equity avg `-5.8841` n `169`; fx avg `0.0545` n `6`; index avg `-0.69` n `27`; metal avg `0.1155` n `21`; unknown avg `9.7767` n `1011`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1374`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0996`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.097`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0843`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0753`, n `668`, weak_sample_signal
