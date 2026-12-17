# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T06:22:26.127599+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0023` n `13`; crypto_alt avg `-0.159` n `240`; crypto_major avg `-0.0301` n `8`; equity avg `-0.0289` n `170`; fx avg `-0.0007` n `6`; index avg `-0.0005` n `27`; metal avg `-0.0205` n `21`; unknown avg `0.0416` n `1276`
- 1h: commodity avg `-0.0249` n `13`; crypto_alt avg `-0.0686` n `240`; crypto_major avg `0.111` n `8`; equity avg `0.2192` n `170`; fx avg `-0.0306` n `6`; index avg `0.0284` n `27`; metal avg `0.0584` n `21`; unknown avg `0.4569` n `1242`
- 4h: commodity avg `0.1124` n `13`; crypto_alt avg `1.1928` n `240`; crypto_major avg `0.3337` n `8`; equity avg `0.2991` n `170`; fx avg `-0.0364` n `6`; index avg `-0.005` n `27`; metal avg `0.1523` n `21`; unknown avg `0.4741` n `1210`
- 24h: commodity avg `1.0816` n `13`; crypto_alt avg `1.722` n `240`; crypto_major avg `1.0131` n `8`; equity avg `3.3731` n `170`; fx avg `-0.1645` n `6`; index avg `0.2959` n `27`; metal avg `0.3326` n `21`; unknown avg `1.9789` n `1077`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1793`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0988`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0652`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.056`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0455`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0414`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0317`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0301`, n `668`, weak_sample_signal
