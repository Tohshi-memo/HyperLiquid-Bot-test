# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T20:22:27.425410+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.3699` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.3128` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.2284` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.1225` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0191` n `13`; crypto_alt avg `0.8281` n `240`; crypto_major avg `1.2245` n `8`; equity avg `0.2799` n `169`; fx avg `-0.0024` n `6`; index avg `0.0266` n `27`; metal avg `-0.0269` n `21`; unknown avg `1.0513` n `1257`
- 1h: commodity avg `-0.0501` n `13`; crypto_alt avg `0.425` n `240`; crypto_major avg `0.8631` n `8`; equity avg `0.2345` n `169`; fx avg `-0.0184` n `6`; index avg `0.0295` n `27`; metal avg `-0.085` n `21`; unknown avg `26.942` n `1239`
- 4h: commodity avg `-0.1323` n `13`; crypto_alt avg `-2.2294` n `240`; crypto_major avg `-2.3607` n `8`; equity avg `-0.2382` n `169`; fx avg `-0.0318` n `6`; index avg `0.0092` n `27`; metal avg `-0.0479` n `21`; unknown avg `134.8456` n `1225`
- 24h: commodity avg `-0.4158` n `13`; crypto_alt avg `-4.2755` n `240`; crypto_major avg `-6.8698` n `8`; equity avg `1.8448` n `169`; fx avg `-0.1791` n `6`; index avg `0.1894` n `27`; metal avg `0.4477` n `21`; unknown avg `7.0583` n `1002`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0625`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0477`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0462`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0452`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0433`, n `668`, weak_sample_signal
