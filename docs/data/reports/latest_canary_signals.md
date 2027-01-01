# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T23:07:26.109509+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.03` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-3.7911` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.9182` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.9168` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `-2.1526` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.116` n `13`; crypto_alt avg `-0.3539` n `240`; crypto_major avg `-0.4437` n `8`; equity avg `-0.2096` n `212`; fx avg `0.0014` n `6`; index avg `-0.0287` n `27`; metal avg `-0.0037` n `21`; unknown avg `1.3843` n `1479`
- 1h: commodity avg `0.357` n `13`; crypto_alt avg `-1.1602` n `240`; crypto_major avg `-0.8256` n `8`; equity avg `-0.4725` n `212`; fx avg `-0.0064` n `6`; index avg `-0.0726` n `27`; metal avg `-0.0284` n `21`; unknown avg `1.4446` n `1477`
- 4h: commodity avg `0.7561` n `13`; crypto_alt avg `-2.8421` n `240`; crypto_major avg `-3.035` n `8`; equity avg `-0.8824` n `212`; fx avg `-0.0305` n `6`; index avg `-0.1168` n `27`; metal avg `-0.1182` n `21`; unknown avg `0.8157` n `1237`
- 24h: commodity avg `0.7514` n `13`; crypto_alt avg `-1.7454` n `240`; crypto_major avg `-2.4082` n `8`; equity avg `-0.747` n `212`; fx avg `0.0003` n `6`; index avg `-0.1007` n `27`; metal avg `-0.1242` n `21`; unknown avg `0.3041` n `1078`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1311`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1275`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1148`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1107`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1055`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.104`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1029`, n `668`, weak_sample_signal
