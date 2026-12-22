# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T07:07:29.543833+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.4187` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.083` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.9516` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0486` n `13`; crypto_alt avg `-0.1472` n `240`; crypto_major avg `-0.1947` n `8`; equity avg `-0.2882` n `188`; fx avg `0.0001` n `6`; index avg `-0.0457` n `27`; metal avg `-0.0474` n `21`; unknown avg `1.7877` n `1274`
- 1h: commodity avg `0.1859` n `13`; crypto_alt avg `-0.4282` n `240`; crypto_major avg `-0.3577` n `8`; equity avg `-0.4799` n `188`; fx avg `0.0076` n `6`; index avg `-0.0494` n `27`; metal avg `-0.2121` n `21`; unknown avg `247.0821` n `1272`
- 4h: commodity avg `0.1888` n `13`; crypto_alt avg `-1.698` n `240`; crypto_major avg `-2.2299` n `8`; equity avg `-1.7343` n `188`; fx avg `0.0166` n `6`; index avg `-0.1469` n `27`; metal avg `-0.2783` n `21`; unknown avg `2.4685` n `1226`
- 24h: commodity avg `0.7137` n `13`; crypto_alt avg `-3.4706` n `240`; crypto_major avg `-3.3249` n `8`; equity avg `-2.9401` n `187`; fx avg `0.0635` n `6`; index avg `-0.2596` n `27`; metal avg `-0.5691` n `21`; unknown avg `0.5237` n `794`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1251`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1013`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
