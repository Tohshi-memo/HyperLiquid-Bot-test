# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T17:37:27.024935+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `4.008` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `3.9936` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_commodity_crypto_divergence: score `3.9465` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `3.9097` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `3.0498` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_equity_divergence: score `2.8576` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.36` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0027` n `13`; crypto_alt avg `0.2127` n `240`; crypto_major avg `0.3946` n `8`; equity avg `0.1946` n `169`; fx avg `0.0` n `6`; index avg `0.0092` n `27`; metal avg `-0.001` n `21`; unknown avg `4.13` n `1269`
- 1h: commodity avg `0.0521` n `13`; crypto_alt avg `3.9065` n `240`; crypto_major avg `4.0457` n `8`; equity avg `0.9959` n `169`; fx avg `-0.0029` n `6`; index avg `0.0992` n `27`; metal avg `0.0377` n `21`; unknown avg `9.5042` n `1247`
- 4h: commodity avg `0.0332` n `13`; crypto_alt avg `3.6573` n `240`; crypto_major avg `3.9797` n `8`; equity avg `1.1221` n `169`; fx avg `0.0257` n `6`; index avg `0.1029` n `27`; metal avg `0.07` n `21`; unknown avg `7.8732` n `1223`
- 24h: commodity avg `-0.1362` n `13`; crypto_alt avg `-8.9541` n `240`; crypto_major avg `-9.7962` n `8`; equity avg `-1.4064` n `169`; fx avg `-0.0224` n `6`; index avg `-0.1149` n `27`; metal avg `-0.0328` n `21`; unknown avg `188.9704` n `1059`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1048`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0678`, n `668`, weak_sample_signal
