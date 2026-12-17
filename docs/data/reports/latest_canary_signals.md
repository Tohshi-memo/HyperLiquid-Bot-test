# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T07:44:25.905443+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0255` n `13`; crypto_alt avg `-0.0834` n `240`; crypto_major avg `0.0714` n `8`; equity avg `-0.0703` n `170`; fx avg `0.0171` n `6`; index avg `-0.0086` n `27`; metal avg `-0.0114` n `21`; unknown avg `-0.0973` n `1280`
- 1h: commodity avg `0.0154` n `13`; crypto_alt avg `-0.0122` n `240`; crypto_major avg `0.4026` n `8`; equity avg `-0.0978` n `170`; fx avg `0.0284` n `6`; index avg `-0.0294` n `27`; metal avg `0.008` n `21`; unknown avg `-0.2472` n `1260`
- 4h: commodity avg `-0.1454` n `13`; crypto_alt avg `0.5533` n `240`; crypto_major avg `0.7072` n `8`; equity avg `0.5352` n `170`; fx avg `-0.0323` n `6`; index avg `0.0226` n `27`; metal avg `0.1955` n `21`; unknown avg `-0.5012` n `1216`
- 24h: commodity avg `0.8601` n `13`; crypto_alt avg `1.9802` n `240`; crypto_major avg `1.829` n `8`; equity avg `3.3549` n `170`; fx avg `-0.1247` n `6`; index avg `0.2722` n `27`; metal avg `0.2643` n `21`; unknown avg `1.7138` n `1079`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1761`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0688`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0629`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0534`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0463`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0405`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0298`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0286`, n `668`, weak_sample_signal
