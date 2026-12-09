# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T06:07:32.288281+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.2` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0141` n `13`; crypto_alt avg `0.1977` n `240`; crypto_major avg `0.1234` n `8`; equity avg `0.0888` n `169`; fx avg `-0.0052` n `6`; index avg `0.0231` n `27`; metal avg `-0.0295` n `21`; unknown avg `0.664` n `1228`
- 1h: commodity avg `-0.0302` n `13`; crypto_alt avg `-0.0625` n `240`; crypto_major avg `0.0195` n `8`; equity avg `-0.0906` n `169`; fx avg `0.0109` n `6`; index avg `-0.012` n `27`; metal avg `-0.1424` n `21`; unknown avg `0.0707` n `1230`
- 4h: commodity avg `-0.0818` n `13`; crypto_alt avg `-0.6678` n `240`; crypto_major avg `-0.5188` n `8`; equity avg `-0.8929` n `169`; fx avg `0.0167` n `6`; index avg `-0.0837` n `27`; metal avg `0.0511` n `21`; unknown avg `0.0891` n `1218`
- 24h: commodity avg `0.1411` n `13`; crypto_alt avg `-1.6813` n `240`; crypto_major avg `-0.8294` n `8`; equity avg `-2.2558` n `169`; fx avg `0.0676` n `6`; index avg `-0.1526` n `27`; metal avg `-0.391` n `21`; unknown avg `1.4553` n `1078`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1236`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1234`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1105`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0976`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0933`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
