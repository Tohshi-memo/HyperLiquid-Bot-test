# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T23:37:35.249958+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.43` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-4.1014` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-3.2948` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.2121` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.4698` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0019` n `13`; crypto_alt avg `-0.3445` n `240`; crypto_major avg `-0.4003` n `8`; equity avg `0.0284` n `212`; fx avg `0.0022` n `6`; index avg `-0.015` n `27`; metal avg `-0.0164` n `21`; unknown avg `3.1161` n `1503`
- 1h: commodity avg `0.187` n `13`; crypto_alt avg `-0.9549` n `240`; crypto_major avg `-0.911` n `8`; equity avg `-0.4752` n `212`; fx avg `0.0017` n `6`; index avg `-0.0965` n `27`; metal avg `-0.012` n `21`; unknown avg `3.5888` n `1479`
- 4h: commodity avg `0.7388` n `13`; crypto_alt avg `-3.1174` n `240`; crypto_major avg `-3.3626` n `8`; equity avg `-0.8928` n `212`; fx avg `-0.0238` n `6`; index avg `-0.1505` n `27`; metal avg `-0.0678` n `21`; unknown avg `1.3298` n `1237`
- 24h: commodity avg `0.7624` n `13`; crypto_alt avg `-1.6247` n `240`; crypto_major avg `-2.2738` n `8`; equity avg `-0.7055` n `212`; fx avg `0.0027` n `6`; index avg `-0.1313` n `27`; metal avg `-0.0895` n `21`; unknown avg `0.9653` n `1083`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1278`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1273`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1243`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.123`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1114`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1106`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1094`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1009`, n `668`, weak_sample_signal
