# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T04:22:27.473755+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.8589` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0043` n `13`; crypto_alt avg `0.0987` n `240`; crypto_major avg `-0.1033` n `8`; equity avg `0.0012` n `170`; fx avg `0.0104` n `6`; index avg `-0.003` n `27`; metal avg `-0.011` n `21`; unknown avg `-0.0142` n `1278`
- 1h: commodity avg `-0.0498` n `13`; crypto_alt avg `0.3737` n `240`; crypto_major avg `0.2224` n `8`; equity avg `0.1001` n `170`; fx avg `0.0075` n `6`; index avg `-0.0162` n `27`; metal avg `-0.0018` n `21`; unknown avg `0.4883` n `1240`
- 4h: commodity avg `0.3493` n `13`; crypto_alt avg `2.0795` n `240`; crypto_major avg `2.1366` n `8`; equity avg `1.0102` n `170`; fx avg `-0.0006` n `6`; index avg `0.0467` n `27`; metal avg `0.2777` n `21`; unknown avg `2.9786` n `1238`
- 24h: commodity avg `1.0261` n `13`; crypto_alt avg `0.8515` n `240`; crypto_major avg `0.1683` n `8`; equity avg `3.0425` n `170`; fx avg `-0.1192` n `6`; index avg `0.2128` n `27`; metal avg `0.107` n `21`; unknown avg `1.3421` n `1089`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.173`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0999`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0777`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.07`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0643`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0633`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0462`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0409`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0321`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0307`, n `668`, weak_sample_signal
