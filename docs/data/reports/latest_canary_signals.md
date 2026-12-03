# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T20:37:24.808519+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `2.2606` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-2.2601` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.077` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `-2.0312` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `1.5902` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0049` n `13`; crypto_alt avg `0.0756` n `240`; crypto_major avg `0.0775` n `8`; equity avg `0.0938` n `169`; fx avg `-0.0101` n `6`; index avg `-0.0019` n `27`; metal avg `-0.0231` n `21`; unknown avg `0.0939` n `1265`
- 1h: commodity avg `0.0368` n `13`; crypto_alt avg `0.9394` n `240`; crypto_major avg `1.4904` n `8`; equity avg `0.4634` n `169`; fx avg `-0.0159` n `6`; index avg `0.0386` n `27`; metal avg `-0.0998` n `21`; unknown avg `28.4236` n `1245`
- 4h: commodity avg `-0.191` n `13`; crypto_alt avg `-1.981` n `240`; crypto_major avg `-2.268` n `8`; equity avg `-0.2368` n `169`; fx avg `-0.0407` n `6`; index avg `-0.0074` n `27`; metal avg `-0.0079` n `21`; unknown avg `134.1345` n `1221`
- 24h: commodity avg `-0.3704` n `13`; crypto_alt avg `-4.3719` n `240`; crypto_major avg `-6.7905` n `8`; equity avg `2.0718` n `169`; fx avg `-0.1955` n `6`; index avg `0.1975` n `27`; metal avg `0.4088` n `21`; unknown avg `0.9935` n `1000`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0623`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0618`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0484`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0473`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0457`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0435`, n `668`, weak_sample_signal
