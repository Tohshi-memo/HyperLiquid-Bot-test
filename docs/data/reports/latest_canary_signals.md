# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T01:07:28.142820+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-3.3012` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `3.13` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `-2.7022` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.6601` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.8157` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.141` n `13`; crypto_alt avg `0.2023` n `240`; crypto_major avg `0.4745` n `8`; equity avg `0.0371` n `212`; fx avg `-0.0054` n `6`; index avg `0.0084` n `27`; metal avg `-0.0069` n `21`; unknown avg `0.5939` n `1481`
- 1h: commodity avg `0.1744` n `13`; crypto_alt avg `-0.7999` n `240`; crypto_major avg `-0.4345` n `8`; equity avg `-0.0847` n `212`; fx avg `-0.0194` n `6`; index avg `-0.0154` n `27`; metal avg `-0.0583` n `21`; unknown avg `0.0403` n `1481`
- 4h: commodity avg `0.4883` n `13`; crypto_alt avg `-3.117` n `240`; crypto_major avg `-2.8129` n `8`; equity avg `-0.9972` n `212`; fx avg `-0.0408` n `6`; index avg `-0.1528` n `27`; metal avg `-0.1107` n `21`; unknown avg `3.327` n `1429`
- 24h: commodity avg `0.9712` n `13`; crypto_alt avg `-2.7782` n `240`; crypto_major avg `-2.9207` n `8`; equity avg `-1.0059` n `212`; fx avg `-0.0211` n `6`; index avg `-0.163` n `27`; metal avg `-0.1477` n `21`; unknown avg `1.423` n `1129`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1358`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1298`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1282`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1282`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1257`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.125`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1241`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1191`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
