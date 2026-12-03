# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T19:22:30.541444+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-3.2108` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_commodity_crypto_divergence: score `-2.6559` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.6325` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.5534` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0215` n `13`; crypto_alt avg `-0.8582` n `240`; crypto_major avg `-0.8867` n `8`; equity avg `-0.1557` n `169`; fx avg `-0.0028` n `6`; index avg `-0.0022` n `27`; metal avg `-0.0332` n `21`; unknown avg `0.0193` n `1265`
- 1h: commodity avg `-0.0784` n `13`; crypto_alt avg `0.3714` n `240`; crypto_major avg `0.2016` n `8`; equity avg `-0.1194` n `169`; fx avg `0.0069` n `6`; index avg `-0.0012` n `27`; metal avg `0.1148` n `21`; unknown avg `159.8203` n `1253`
- 4h: commodity avg `0.1071` n `13`; crypto_alt avg `-2.8305` n `240`; crypto_major avg `-2.5488` n `8`; equity avg `0.662` n `169`; fx avg `-0.0083` n `6`; index avg `0.0837` n `27`; metal avg `0.0046` n `21`; unknown avg `131.2369` n `1227`
- 24h: commodity avg `-0.4826` n `13`; crypto_alt avg `-4.5495` n `240`; crypto_major avg `-7.4626` n `8`; equity avg `1.8476` n `169`; fx avg `-0.1506` n `6`; index avg `0.1801` n `27`; metal avg `0.545` n `21`; unknown avg `200.7274` n `1000`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0574`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0482`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0458`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0436`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0426`, n `668`, weak_sample_signal
