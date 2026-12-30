# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T06:22:32.736803+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0969` n `13`; crypto_alt avg `-0.0428` n `240`; crypto_major avg `0.092` n `8`; equity avg `0.0805` n `206`; fx avg `-0.0183` n `6`; index avg `0.0075` n `27`; metal avg `0.0367` n `21`; unknown avg `1.6572` n `1506`
- 1h: commodity avg `-0.3419` n `13`; crypto_alt avg `-0.207` n `240`; crypto_major avg `0.054` n `8`; equity avg `-0.005` n `206`; fx avg `-0.0193` n `6`; index avg `0.0009` n `27`; metal avg `0.0924` n `21`; unknown avg `1.2567` n `1456`
- 4h: commodity avg `-0.2789` n `13`; crypto_alt avg `1.467` n `240`; crypto_major avg `1.1034` n `8`; equity avg `0.3765` n `206`; fx avg `-0.076` n `6`; index avg `0.0463` n `27`; metal avg `0.2269` n `21`; unknown avg `2.6223` n `1430`
- 24h: commodity avg `-0.862` n `13`; crypto_alt avg `0.8122` n `240`; crypto_major avg `-1.013` n `8`; equity avg `-1.0741` n `206`; fx avg `-0.1259` n `6`; index avg `-0.0649` n `27`; metal avg `-0.4177` n `21`; unknown avg `1.8675` n `1080`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1646`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1527`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1414`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1336`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1104`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0909`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
