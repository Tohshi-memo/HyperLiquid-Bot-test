# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T05:52:38.461802+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-3.4293` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-3.34` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `3.2536` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_commodity_crypto_divergence: score `-2.9453` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_index_leads_crypto: score `2.445` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_crypto_metal_divergence: score `-2.442` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `-2.3312` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_equity_divergence: score `-1.9061` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0452` n `13`; crypto_alt avg `-0.7676` n `240`; crypto_major avg `-0.7538` n `8`; equity avg `-0.1616` n `168`; fx avg `-0.0031` n `6`; index avg `-0.0064` n `27`; metal avg `0.032` n `21`; unknown avg `47.0204` n `1265`
- 1h: commodity avg `-0.145` n `13`; crypto_alt avg `-2.0938` n `240`; crypto_major avg `-2.4762` n `8`; equity avg `-0.5701` n `168`; fx avg `0.0332` n `6`; index avg `-0.0312` n `27`; metal avg `-0.0342` n `21`; unknown avg `41.1596` n `1251`
- 4h: commodity avg `-0.2347` n `13`; crypto_alt avg `-2.1542` n `240`; crypto_major avg `-3.18` n `8`; equity avg `0.2493` n `168`; fx avg `-0.0597` n `6`; index avg `0.0736` n `27`; metal avg `0.16` n `21`; unknown avg `170.4445` n `1225`
- 24h: commodity avg `-0.2935` n `13`; crypto_alt avg `-2.2635` n `240`; crypto_major avg `-4.371` n `8`; equity avg `2.4863` n `168`; fx avg `-0.1711` n `6`; index avg `0.2545` n `27`; metal avg `1.0165` n `21`; unknown avg `241.4264` n `966`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.072`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0583`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0581`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.053`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0507`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0422`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0421`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.042`, n `668`, weak_sample_signal
