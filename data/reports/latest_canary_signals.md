# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T23:52:31.958780+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.52` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-3.8685` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-3.1574` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.0947` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-2.4048` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0879` n `13`; crypto_alt avg `0.1956` n `240`; crypto_major avg `0.1503` n `8`; equity avg `0.0673` n `212`; fx avg `-0.0013` n `6`; index avg `0.0145` n `27`; metal avg `-0.0032` n `21`; unknown avg `2.2266` n `1503`
- 1h: commodity avg `0.0586` n `13`; crypto_alt avg `-0.2763` n `240`; crypto_major avg `-0.4715` n `8`; equity avg `-0.1815` n `212`; fx avg `0.0054` n `6`; index avg `-0.0485` n `27`; metal avg `0.0074` n `21`; unknown avg `4.8408` n `1479`
- 4h: commodity avg `0.6376` n `13`; crypto_alt avg `-2.9371` n `240`; crypto_major avg `-3.2309` n `8`; equity avg `-0.8261` n `212`; fx avg `-0.0239` n `6`; index avg `-0.1362` n `27`; metal avg `-0.0735` n `21`; unknown avg `1.7702` n `1237`
- 24h: commodity avg `0.6466` n `13`; crypto_alt avg `-1.4652` n `240`; crypto_major avg `-2.2375` n `8`; equity avg `-0.5943` n `212`; fx avg `0.0041` n `6`; index avg `-0.1125` n `27`; metal avg `-0.0777` n `21`; unknown avg `1.3838` n `1085`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.129`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1275`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1252`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1232`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1102`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1087`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
