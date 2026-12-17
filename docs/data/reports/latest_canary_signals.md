# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T03:22:24.357891+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.7201` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0709` n `13`; crypto_alt avg `-0.0039` n `240`; crypto_major avg `-0.1559` n `8`; equity avg `-0.1119` n `170`; fx avg `0.0042` n `6`; index avg `-0.0236` n `27`; metal avg `0.0654` n `21`; unknown avg `-0.2449` n `1276`
- 1h: commodity avg `0.199` n `13`; crypto_alt avg `0.665` n `240`; crypto_major avg `-0.0142` n `8`; equity avg `-0.1756` n `170`; fx avg `0.0049` n `6`; index avg `-0.0338` n `27`; metal avg `0.0687` n `21`; unknown avg `-0.2437` n `1262`
- 4h: commodity avg `0.406` n `13`; crypto_alt avg `1.8166` n `240`; crypto_major avg `1.9236` n `8`; equity avg `0.5065` n `170`; fx avg `-0.0429` n `6`; index avg `-0.0021` n `27`; metal avg `0.2035` n `21`; unknown avg `1.7921` n `1248`
- 24h: commodity avg `1.0596` n `13`; crypto_alt avg `0.5297` n `240`; crypto_major avg `0.3718` n `8`; equity avg `3.3429` n `170`; fx avg `-0.1655` n `6`; index avg `0.2342` n `27`; metal avg `0.1436` n `21`; unknown avg `1.5213` n `1101`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1688`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0691`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.052`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0464`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0409`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.032`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.031`, n `668`, weak_sample_signal
