# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T14:22:39.593591+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `2.4977` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `2.4826` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_equity_divergence: score `1.7764` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0518` n `13`; crypto_alt avg `0.3639` n `240`; crypto_major avg `-0.0365` n `8`; equity avg `0.0786` n `168`; fx avg `0.0082` n `6`; index avg `-0.0033` n `27`; metal avg `-0.0013` n `21`; unknown avg `159.2682` n `1264`
- 1h: commodity avg `-0.0745` n `13`; crypto_alt avg `2.0568` n `240`; crypto_major avg `2.4081` n `8`; equity avg `0.6317` n `168`; fx avg `-0.0009` n `6`; index avg `0.0388` n `27`; metal avg `-0.0896` n `21`; unknown avg `7.0298` n `1253`
- 4h: commodity avg `-0.2865` n `13`; crypto_alt avg `2.1612` n `240`; crypto_major avg `0.311` n `8`; equity avg `-0.2556` n `168`; fx avg `-0.0358` n `6`; index avg `-0.0449` n `27`; metal avg `-0.047` n `21`; unknown avg `164.3894` n `1227`
- 24h: commodity avg `-0.663` n `13`; crypto_alt avg `-3.1905` n `240`; crypto_major avg `-6.6026` n `8`; equity avg `1.1891` n `168`; fx avg `-0.267` n `6`; index avg `0.0504` n `27`; metal avg `0.5536` n `21`; unknown avg `264.2616` n `1003`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0674`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0609`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.06`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0587`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0533`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0487`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0487`, n `668`, weak_sample_signal
