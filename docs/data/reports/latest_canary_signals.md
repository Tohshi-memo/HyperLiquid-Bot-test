# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T21:07:28.147569+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0063` n `13`; crypto_alt avg `0.1951` n `240`; crypto_major avg `0.0708` n `8`; equity avg `0.0072` n `170`; fx avg `0.0016` n `6`; index avg `-0.0006` n `27`; metal avg `0.0041` n `21`; unknown avg `0.1318` n `1150`
- 1h: commodity avg `0.0086` n `13`; crypto_alt avg `0.4252` n `240`; crypto_major avg `0.4042` n `8`; equity avg `0.0777` n `170`; fx avg `0.0044` n `6`; index avg `0.0059` n `27`; metal avg `0.0112` n `21`; unknown avg `2.6244` n `1140`
- 4h: commodity avg `0.0018` n `13`; crypto_alt avg `-0.2827` n `240`; crypto_major avg `-0.1082` n `8`; equity avg `-0.0579` n `170`; fx avg `0.0018` n `6`; index avg `-0.0009` n `27`; metal avg `0.0017` n `21`; unknown avg `6.2544` n `1088`
- 24h: commodity avg `-0.1164` n `13`; crypto_alt avg `1.9802` n `240`; crypto_major avg `3.0387` n `8`; equity avg `0.4594` n `170`; fx avg `0.0603` n `6`; index avg `0.0054` n `27`; metal avg `0.0782` n `21`; unknown avg `25.3334` n `947`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0628`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
