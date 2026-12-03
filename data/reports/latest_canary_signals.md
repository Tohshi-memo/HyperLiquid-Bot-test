# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T10:07:37.463030+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-2.7734` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.4039` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.3458` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `-2.1394` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-2.0444` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.8048` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0393` n `13`; crypto_alt avg `0.3777` n `240`; crypto_major avg `0.7552` n `8`; equity avg `0.0524` n `168`; fx avg `0.0033` n `6`; index avg `0.0043` n `27`; metal avg `0.1869` n `21`; unknown avg `0.279` n `1179`
- 1h: commodity avg `-0.099` n `13`; crypto_alt avg `-1.8466` n `240`; crypto_major avg `-1.8458` n `8`; equity avg `-0.5391` n `168`; fx avg `-0.012` n `6`; index avg `-0.041` n `27`; metal avg `0.2936` n `21`; unknown avg `0.4634` n `1175`
- 4h: commodity avg `-0.1396` n `13`; crypto_alt avg `-2.0342` n `240`; crypto_major avg `-2.4854` n `8`; equity avg `-0.441` n `168`; fx avg `-0.0098` n `6`; index avg `-0.0815` n `27`; metal avg `0.288` n `21`; unknown avg `0.5999` n `1123`
- 24h: commodity avg `-0.6093` n `13`; crypto_alt avg `-4.7766` n `240`; crypto_major avg `-7.1716` n `8`; equity avg `1.9777` n `168`; fx avg `-0.3088` n `6`; index avg `0.1328` n `27`; metal avg `0.9934` n `21`; unknown avg `287.8506` n `961`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0619`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0586`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0535`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.052`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0516`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0505`, n `668`, weak_sample_signal
