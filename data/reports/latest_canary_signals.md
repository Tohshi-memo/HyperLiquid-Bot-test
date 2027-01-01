# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T21:22:45.169610+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-3.0999` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.4961` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.4922` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-2.142` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `-1.6318` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.6312` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0261` n `13`; crypto_alt avg `-0.8299` n `240`; crypto_major avg `-0.8653` n `8`; equity avg `-0.199` n `212`; fx avg `-0.0041` n `6`; index avg `-0.0236` n `27`; metal avg `-0.0112` n `21`; unknown avg `0.8027` n `1507`
- 1h: commodity avg `0.2452` n `13`; crypto_alt avg `-1.4831` n `240`; crypto_major avg `-1.6817` n `8`; equity avg `-0.3134` n `212`; fx avg `-0.0046` n `6`; index avg `-0.0505` n `27`; metal avg `-0.0499` n `21`; unknown avg `1.893` n `1283`
- 4h: commodity avg `0.553` n `13`; crypto_alt avg `-2.4457` n `240`; crypto_major avg `-2.5469` n `8`; equity avg `-0.4049` n `212`; fx avg `-0.0031` n `6`; index avg `-0.0508` n `27`; metal avg `-0.0547` n `21`; unknown avg `2.5666` n `1211`
- 24h: commodity avg `0.4505` n `13`; crypto_alt avg `-0.2824` n `240`; crypto_major avg `-1.3256` n `8`; equity avg `-0.2949` n `212`; fx avg `0.0407` n `6`; index avg `-0.0396` n `27`; metal avg `-0.0819` n `21`; unknown avg `1.9443` n `1060`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1417`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1384`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.128`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1227`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.122`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1154`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1122`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1033`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0955`, n `668`, weak_sample_signal
