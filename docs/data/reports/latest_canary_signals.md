# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T09:07:29.224234+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0524` n `13`; crypto_alt avg `0.0523` n `240`; crypto_major avg `-0.173` n `8`; equity avg `0.2263` n `170`; fx avg `0.0037` n `6`; index avg `0.0139` n `27`; metal avg `-0.0302` n `21`; unknown avg `-0.0017` n `1262`
- 1h: commodity avg `0.0885` n `13`; crypto_alt avg `0.3632` n `240`; crypto_major avg `0.0719` n `8`; equity avg `0.5712` n `170`; fx avg `0.0176` n `6`; index avg `0.0688` n `27`; metal avg `0.0469` n `21`; unknown avg `-0.0957` n `1238`
- 4h: commodity avg `-0.0425` n `13`; crypto_alt avg `0.4091` n `240`; crypto_major avg `0.3614` n `8`; equity avg `0.87` n `170`; fx avg `0.0004` n `6`; index avg `0.1176` n `27`; metal avg `0.1239` n `21`; unknown avg `0.101` n `1152`
- 24h: commodity avg `1.0768` n `13`; crypto_alt avg `2.5671` n `240`; crypto_major avg `1.8254` n `8`; equity avg `3.9488` n `170`; fx avg `-0.1349` n `6`; index avg `0.3562` n `27`; metal avg `0.5362` n `21`; unknown avg `1.8292` n `1099`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1732`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0602`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0446`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0418`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0408`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0276`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0267`, n `668`, weak_sample_signal
