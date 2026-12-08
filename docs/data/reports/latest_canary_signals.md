# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T18:52:29.205943+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `1.6734` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `1.5313` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0369` n `13`; crypto_alt avg `-0.0262` n `240`; crypto_major avg `0.1234` n `8`; equity avg `0.1418` n `169`; fx avg `-0.0032` n `6`; index avg `0.0284` n `27`; metal avg `0.0114` n `21`; unknown avg `1.1032` n `1273`
- 1h: commodity avg `-0.0315` n `13`; crypto_alt avg `0.4932` n `240`; crypto_major avg `1.1002` n `8`; equity avg `-0.0332` n `169`; fx avg `-0.0023` n `6`; index avg `0.014` n `27`; metal avg `0.0082` n `21`; unknown avg `3.9709` n `1257`
- 4h: commodity avg `-0.0648` n `13`; crypto_alt avg `0.2848` n `240`; crypto_major avg `1.3955` n `8`; equity avg `-0.2779` n `169`; fx avg `0.0336` n `6`; index avg `-0.0455` n `27`; metal avg `-0.1358` n `21`; unknown avg `2.8977` n `1240`
- 24h: commodity avg `0.0167` n `13`; crypto_alt avg `1.1564` n `240`; crypto_major avg `0.2843` n `8`; equity avg `4.3942` n `169`; fx avg `0.1199` n `6`; index avg `0.1343` n `27`; metal avg `-0.0597` n `21`; unknown avg `11.1355` n `1134`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1351`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.135`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1117`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
