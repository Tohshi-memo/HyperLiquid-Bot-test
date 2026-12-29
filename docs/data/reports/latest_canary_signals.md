# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T14:07:44.964715+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.021` n `13`; crypto_alt avg `-0.2148` n `240`; crypto_major avg `-0.0174` n `8`; equity avg `0.126` n `206`; fx avg `0.0034` n `6`; index avg `0.0092` n `27`; metal avg `-0.0395` n `21`; unknown avg `0.1813` n `1382`
- 1h: commodity avg `0.0929` n `13`; crypto_alt avg `-0.4384` n `240`; crypto_major avg `-0.1901` n `8`; equity avg `-0.0376` n `206`; fx avg `0.0253` n `6`; index avg `-0.0134` n `27`; metal avg `-0.0147` n `21`; unknown avg `0.2887` n `1384`
- 4h: commodity avg `-0.2163` n `13`; crypto_alt avg `-0.4794` n `240`; crypto_major avg `-0.8259` n `8`; equity avg `-0.0377` n `206`; fx avg `0.0304` n `6`; index avg `-0.0089` n `27`; metal avg `-0.3913` n `21`; unknown avg `1.5224` n `1361`
- 24h: commodity avg `-0.393` n `13`; crypto_alt avg `0.7746` n `240`; crypto_major avg `-0.6731` n `8`; equity avg `1.1753` n `206`; fx avg `-0.0693` n `6`; index avg `0.0979` n `27`; metal avg `0.1756` n `21`; unknown avg `261.1968` n `1100`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1351`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1301`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0935`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
