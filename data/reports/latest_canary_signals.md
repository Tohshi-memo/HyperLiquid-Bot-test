# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T14:37:30.775707+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_commodity_crypto_divergence: score `3.7259` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `3.6502` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.3937` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_equity_divergence: score `2.1974` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `2.1044` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0508` n `13`; crypto_alt avg `1.2447` n `240`; crypto_major avg `1.2665` n `8`; equity avg `0.9676` n `168`; fx avg `0.0072` n `6`; index avg `0.0587` n `27`; metal avg `0.1233` n `21`; unknown avg `158.0396` n `1266`
- 1h: commodity avg `-0.0499` n `13`; crypto_alt avg `3.3199` n `240`; crypto_major avg `3.676` n `8`; equity avg `1.4786` n `168`; fx avg `-0.0016` n `6`; index avg `0.0844` n `27`; metal avg `0.0258` n `21`; unknown avg `2.5656` n `1256`
- 4h: commodity avg `-0.1972` n `13`; crypto_alt avg `3.8072` n `240`; crypto_major avg `2.1965` n `8`; equity avg `0.849` n `168`; fx avg `-0.0308` n `6`; index avg `0.0143` n `27`; metal avg `0.0921` n `21`; unknown avg `3.1312` n `1235`
- 24h: commodity avg `-0.7296` n `13`; crypto_alt avg `-2.2022` n `240`; crypto_major avg `-5.5861` n `8`; equity avg `1.9563` n `168`; fx avg `-0.2538` n `6`; index avg `0.1262` n `27`; metal avg `0.6757` n `21`; unknown avg `265.1717` n `1001`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0827`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0656`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0585`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0543`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0522`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0484`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0467`, n `668`, weak_sample_signal
