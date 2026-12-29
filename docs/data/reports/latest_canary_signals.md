# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T13:07:33.800173+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0618` n `13`; crypto_alt avg `0.1018` n `240`; crypto_major avg `0.0327` n `8`; equity avg `0.1574` n `206`; fx avg `-0.0029` n `6`; index avg `0.0082` n `27`; metal avg `-0.0872` n `21`; unknown avg `-0.0185` n `1386`
- 1h: commodity avg `-0.0783` n `13`; crypto_alt avg `0.3701` n `240`; crypto_major avg `0.1893` n `8`; equity avg `0.2944` n `206`; fx avg `-0.0315` n `6`; index avg `0.0256` n `27`; metal avg `-0.1368` n `21`; unknown avg `0.8217` n `1382`
- 4h: commodity avg `-0.3164` n `13`; crypto_alt avg `0.0244` n `240`; crypto_major avg `-0.7822` n `8`; equity avg `-0.2057` n `206`; fx avg `-0.0145` n `6`; index avg `-0.0145` n `27`; metal avg `-0.3816` n `21`; unknown avg `1.9773` n `1365`
- 24h: commodity avg `-0.5018` n `13`; crypto_alt avg `1.3862` n `240`; crypto_major avg `-0.2408` n `8`; equity avg `1.5122` n `206`; fx avg `-0.0994` n `6`; index avg `0.1326` n `27`; metal avg `0.2878` n `21`; unknown avg `147.5909` n `1106`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1304`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1302`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1128`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1027`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
