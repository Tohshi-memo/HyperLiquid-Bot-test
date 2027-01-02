# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T00:52:41.419858+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.7` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-4.3631` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-3.8713` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.8264` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.8594` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.1832` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0467` n `13`; crypto_alt avg `-0.0064` n `240`; crypto_major avg `-0.052` n `8`; equity avg `0.0563` n `212`; fx avg `-0.0013` n `6`; index avg `0.0097` n `27`; metal avg `0.0004` n `21`; unknown avg `1.0463` n `1505`
- 1h: commodity avg `0.061` n `13`; crypto_alt avg `-1.382` n `240`; crypto_major avg `-1.2359` n `8`; equity avg `-0.3562` n `212`; fx avg `-0.01` n `6`; index avg `-0.0527` n `27`; metal avg `-0.0773` n `21`; unknown avg `0.228` n `1457`
- 4h: commodity avg `0.3613` n `13`; crypto_alt avg `-3.918` n `240`; crypto_major avg `-4.0018` n `8`; equity avg `-1.1424` n `212`; fx avg `-0.0324` n `6`; index avg `-0.1754` n `27`; metal avg `-0.1305` n `21`; unknown avg `0.7945` n `1229`
- 24h: commodity avg `0.851` n `13`; crypto_alt avg `-2.8235` n `240`; crypto_major avg `-3.3176` n `8`; equity avg `-1.0053` n `212`; fx avg `-0.0163` n `6`; index avg `-0.1653` n `27`; metal avg `-0.1453` n `21`; unknown avg `1.6752` n `1129`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1278`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1273`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1266`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1262`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1244`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1217`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.112`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.111`, n `668`, weak_sample_signal
