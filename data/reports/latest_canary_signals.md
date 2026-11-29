# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T21:22:27.233802+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0024` n `13`; crypto_alt avg `-0.3492` n `239`; crypto_major avg `-0.3378` n `8`; equity avg `-0.1625` n `168`; fx avg `0.004` n `6`; index avg `-0.0175` n `27`; metal avg `-0.0095` n `21`; unknown avg `0.6639` n `1261`
- 1h: commodity avg `0.0046` n `13`; crypto_alt avg `-0.6141` n `239`; crypto_major avg `-0.7165` n `8`; equity avg `-0.538` n `168`; fx avg `0.0103` n `6`; index avg `-0.0467` n `27`; metal avg `-0.0479` n `21`; unknown avg `1.1233` n `1229`
- 4h: commodity avg `0.0498` n `13`; crypto_alt avg `-0.5392` n `239`; crypto_major avg `-0.5372` n `8`; equity avg `-0.2388` n `168`; fx avg `-0.007` n `6`; index avg `-0.0299` n `27`; metal avg `0.0063` n `20`; unknown avg `138.0239` n `1207`
- 24h: commodity avg `-0.0194` n `13`; crypto_alt avg `0.4141` n `239`; crypto_major avg `1.0128` n `8`; equity avg `1.4744` n `168`; fx avg `0.0224` n `6`; index avg `0.1676` n `27`; metal avg `0.0519` n `20`; unknown avg `126.3458` n `1038`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1587`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1472`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1289`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1267`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0732`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0642`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
