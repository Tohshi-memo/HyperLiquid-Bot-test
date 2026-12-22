# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T23:37:26.344379+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `4.9138` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `4.7418` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `4.3169` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.65` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0277` n `13`; crypto_alt avg `-0.4238` n `240`; crypto_major avg `-0.4603` n `8`; equity avg `-0.241` n `188`; fx avg `0.0012` n `6`; index avg `-0.0208` n `27`; metal avg `-0.0216` n `21`; unknown avg `-0.0523` n `1370`
- 1h: commodity avg `-0.0426` n `13`; crypto_alt avg `-0.5688` n `240`; crypto_major avg `-0.3883` n `8`; equity avg `-0.1177` n `188`; fx avg `0.014` n `6`; index avg `-0.0244` n `27`; metal avg `-0.0015` n `21`; unknown avg `-0.0784` n `1352`
- 4h: commodity avg `-0.0726` n `13`; crypto_alt avg `3.7234` n `240`; crypto_major avg `4.8412` n `8`; equity avg `0.5243` n `188`; fx avg `-0.0081` n `6`; index avg `0.0249` n `27`; metal avg `0.0994` n `21`; unknown avg `8.6597` n `1186`
- 24h: commodity avg `0.6848` n `13`; crypto_alt avg `2.6159` n `240`; crypto_major avg `4.648` n `8`; equity avg `-2.2134` n `188`; fx avg `0.0715` n `6`; index avg `-0.2137` n `27`; metal avg `-0.1957` n `21`; unknown avg `5.4592` n `1020`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1326`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1276`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1174`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0729`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0698`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0692`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
