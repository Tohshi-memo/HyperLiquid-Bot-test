# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T23:22:41.078223+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `5.5015` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `5.3297` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `4.6355` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.63` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.028` n `13`; crypto_alt avg `-0.3126` n `240`; crypto_major avg `-0.4386` n `8`; equity avg `-0.0219` n `188`; fx avg `0.0082` n `6`; index avg `-0.007` n `27`; metal avg `0.0205` n `21`; unknown avg `-0.1005` n `1370`
- 1h: commodity avg `-0.0609` n `13`; crypto_alt avg `-0.7752` n `240`; crypto_major avg `-0.8221` n `8`; equity avg `0.049` n `188`; fx avg `0.013` n `6`; index avg `-0.0095` n `27`; metal avg `0.0211` n `21`; unknown avg `0.8688` n `1352`
- 4h: commodity avg `-0.0254` n `13`; crypto_alt avg `4.2289` n `240`; crypto_major avg `5.4761` n `8`; equity avg `0.8406` n `188`; fx avg `-0.009` n `6`; index avg `0.0547` n `27`; metal avg `0.1464` n `21`; unknown avg `10.2655` n `1188`
- 24h: commodity avg `0.6428` n `13`; crypto_alt avg `2.8533` n `240`; crypto_major avg `5.0089` n `8`; equity avg `-2.0855` n `188`; fx avg `0.0724` n `6`; index avg `-0.2129` n `27`; metal avg `-0.1779` n `21`; unknown avg `5.7016` n `1020`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1337`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1283`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1207`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0731`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0691`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0685`, n `668`, weak_sample_signal
