# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T20:52:53.593466+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `3.4284` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `3.4205` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `3.1755` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_commodity_crypto_divergence: score `3.1618` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `3.1291` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `3.001` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0148` n `13`; crypto_alt avg `0.7468` n `240`; crypto_major avg `1.1894` n `8`; equity avg `0.1912` n `188`; fx avg `0.0027` n `6`; index avg `0.01` n `27`; metal avg `0.0305` n `21`; unknown avg `3.3624` n `1364`
- 1h: commodity avg `-0.0057` n `13`; crypto_alt avg `2.3295` n `240`; crypto_major avg `3.1561` n `8`; equity avg `0.1551` n `188`; fx avg `-0.0038` n `6`; index avg `0.0117` n `27`; metal avg `0.027` n `21`; unknown avg `36.0742` n `1330`
- 4h: commodity avg `0.0179` n `13`; crypto_alt avg `2.361` n `240`; crypto_major avg `3.4463` n `8`; equity avg `0.2708` n `188`; fx avg `0.021` n `6`; index avg `0.0285` n `27`; metal avg `0.0258` n `21`; unknown avg `18.5536` n `1332`
- 24h: commodity avg `0.7419` n `13`; crypto_alt avg `1.6972` n `240`; crypto_major avg `4.0437` n `8`; equity avg `-2.2278` n `188`; fx avg `0.0825` n `6`; index avg `-0.1867` n `27`; metal avg `-0.1956` n `21`; unknown avg `2.8851` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1298`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1228`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1183`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0683`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal
