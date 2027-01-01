# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T21:37:55.371394+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.8987` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.2956` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.289` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.8882` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `-1.5261` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.5176` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0018` n `13`; crypto_alt avg `0.1663` n `240`; crypto_major avg `0.1302` n `8`; equity avg `-0.0467` n `212`; fx avg `-0.0008` n `6`; index avg `0.0003` n `27`; metal avg `0.0075` n `21`; unknown avg `1.5008` n `1503`
- 1h: commodity avg `0.1849` n `13`; crypto_alt avg `-1.3523` n `240`; crypto_major avg `-1.5636` n `8`; equity avg `-0.3589` n `212`; fx avg `0.0053` n `6`; index avg `-0.046` n `27`; metal avg `-0.0375` n `21`; unknown avg `0.7601` n `1283`
- 4h: commodity avg `0.5588` n `13`; crypto_alt avg `-2.2482` n `240`; crypto_major avg `-2.3399` n `8`; equity avg `-0.4517` n `212`; fx avg `0.0018` n `6`; index avg `-0.0509` n `27`; metal avg `-0.0443` n `21`; unknown avg `0.955` n `1211`
- 24h: commodity avg `0.4626` n `13`; crypto_alt avg `-0.243` n `240`; crypto_major avg `-1.2428` n `8`; equity avg `-0.3111` n `212`; fx avg `0.0387` n `6`; index avg `-0.0375` n `27`; metal avg `-0.0716` n `21`; unknown avg `-0.0994` n `1070`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1366`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1349`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1225`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1206`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1113`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1086`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1055`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
