# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T07:37:29.546411+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.84` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `1.8508` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.6076` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.035` n `13`; crypto_alt avg `-0.2013` n `240`; crypto_major avg `-0.0629` n `8`; equity avg `0.0437` n `169`; fx avg `-0.0033` n `6`; index avg `0.0083` n `27`; metal avg `0.0852` n `21`; unknown avg `0.2921` n `1276`
- 1h: commodity avg `0.0778` n `13`; crypto_alt avg `0.6795` n `240`; crypto_major avg `1.3324` n `8`; equity avg `0.4748` n `169`; fx avg `0.009` n `6`; index avg `0.0449` n `27`; metal avg `0.195` n `21`; unknown avg `67.5101` n `1258`
- 4h: commodity avg `0.0666` n `13`; crypto_alt avg `0.7376` n `240`; crypto_major avg `1.9085` n `8`; equity avg `0.3009` n `169`; fx avg `0.0488` n `6`; index avg `0.0063` n `27`; metal avg `0.0577` n `21`; unknown avg `1.933` n `1216`
- 24h: commodity avg `0.111` n `13`; crypto_alt avg `-0.891` n `240`; crypto_major avg `0.8343` n `8`; equity avg `-2.0727` n `169`; fx avg `0.0783` n `6`; index avg `-0.1306` n `27`; metal avg `-0.1686` n `21`; unknown avg `48.2347` n `1082`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1375`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.113`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.111`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1059`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
