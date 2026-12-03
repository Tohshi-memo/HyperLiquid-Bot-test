# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T18:07:31.417187+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.8605` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.0157` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0733` n `13`; crypto_alt avg `-0.5417` n `240`; crypto_major avg `-0.6936` n `8`; equity avg `-0.3746` n `169`; fx avg `0.005` n `6`; index avg `-0.0198` n `27`; metal avg `0.012` n `21`; unknown avg `0.0006` n `1247`
- 1h: commodity avg `-0.0617` n `13`; crypto_alt avg `-0.5018` n `240`; crypto_major avg `-1.0249` n `8`; equity avg `-0.226` n `169`; fx avg `-0.0163` n `6`; index avg `-0.0092` n `27`; metal avg `0.0968` n `21`; unknown avg `-0.3329` n `1233`
- 4h: commodity avg `0.3834` n `13`; crypto_alt avg `-0.0814` n `240`; crypto_major avg `0.8283` n `8`; equity avg `2.6888` n `169`; fx avg `0.01` n `6`; index avg `0.2328` n `27`; metal avg `0.1008` n `21`; unknown avg `168.635` n `1221`
- 24h: commodity avg `-0.1801` n `13`; crypto_alt avg `-3.5268` n `240`; crypto_major avg `-5.8415` n `8`; equity avg `2.5807` n `169`; fx avg `-0.1809` n `6`; index avg `0.2118` n `27`; metal avg `0.5252` n `21`; unknown avg `2.2322` n `988`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0572`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0538`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0497`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0471`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0459`, n `668`, weak_sample_signal
