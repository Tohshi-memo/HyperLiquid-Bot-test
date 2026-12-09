# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T04:52:28.705083+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.17` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0159` n `13`; crypto_alt avg `0.1277` n `240`; crypto_major avg `0.1216` n `8`; equity avg `0.1165` n `169`; fx avg `-0.0059` n `6`; index avg `0.0108` n `27`; metal avg `-0.0129` n `21`; unknown avg `-0.0194` n `1274`
- 1h: commodity avg `-0.0318` n `13`; crypto_alt avg `0.2209` n `240`; crypto_major avg `0.462` n `8`; equity avg `0.0473` n `169`; fx avg `0.0288` n `6`; index avg `-0.0086` n `27`; metal avg `0.0628` n `21`; unknown avg `1.7136` n `1248`
- 4h: commodity avg `-0.05` n `13`; crypto_alt avg `-0.795` n `240`; crypto_major avg `-0.4198` n `8`; equity avg `-0.7447` n `169`; fx avg `-0.0412` n `6`; index avg `-0.0532` n `27`; metal avg `0.0874` n `21`; unknown avg `4.275` n `1246`
- 24h: commodity avg `0.1944` n `13`; crypto_alt avg `-0.6434` n `240`; crypto_major avg `-0.1707` n `8`; equity avg `-1.8608` n `169`; fx avg `0.0963` n `6`; index avg `-0.0858` n `27`; metal avg `-0.1154` n `21`; unknown avg `51.0994` n `1078`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1227`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1039`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1027`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1013`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0964`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
