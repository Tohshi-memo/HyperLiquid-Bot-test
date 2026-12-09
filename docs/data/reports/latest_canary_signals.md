# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T13:22:27.045571+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.36` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `2.3911` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.2691` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_metal_divergence: score `1.6445` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0641` n `13`; crypto_alt avg `0.011` n `240`; crypto_major avg `0.1356` n `8`; equity avg `0.0561` n `169`; fx avg `-0.0014` n `6`; index avg `0.0093` n `27`; metal avg `0.0563` n `21`; unknown avg `0.242` n `1274`
- 1h: commodity avg `-0.0174` n `13`; crypto_alt avg `1.1888` n `240`; crypto_major avg `1.7152` n `8`; equity avg `1.0723` n `169`; fx avg `0.0097` n `6`; index avg `0.0823` n `27`; metal avg `0.0707` n `21`; unknown avg `1.1054` n `1254`
- 4h: commodity avg `-0.086` n `13`; crypto_alt avg `0.9628` n `240`; crypto_major avg `2.3051` n `8`; equity avg `1.0192` n `169`; fx avg `0.0415` n `6`; index avg `0.0721` n `27`; metal avg `0.036` n `21`; unknown avg `21.6671` n `1240`
- 24h: commodity avg `-0.3909` n `13`; crypto_alt avg `-0.5289` n `240`; crypto_major avg `3.004` n `8`; equity avg `-0.5509` n `169`; fx avg `0.2056` n `6`; index avg `-0.0337` n `27`; metal avg `0.1455` n `21`; unknown avg `147.4866` n `1084`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1844`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1396`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0883`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0872`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
