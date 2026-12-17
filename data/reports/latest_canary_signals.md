# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T02:07:28.630624+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.1253` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `1.9696` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0239` n `13`; crypto_alt avg `0.0858` n `240`; crypto_major avg `0.0033` n `8`; equity avg `0.2873` n `170`; fx avg `-0.0147` n `6`; index avg `0.0344` n `27`; metal avg `0.0968` n `21`; unknown avg `0.3314` n `1264`
- 1h: commodity avg `0.0515` n `13`; crypto_alt avg `0.5837` n `240`; crypto_major avg `0.5978` n `8`; equity avg `0.5172` n `170`; fx avg `-0.015` n `6`; index avg `0.0654` n `27`; metal avg `0.1039` n `21`; unknown avg `0.5158` n `1264`
- 4h: commodity avg `0.1093` n `13`; crypto_alt avg `1.5245` n `240`; crypto_major avg `2.2346` n `8`; equity avg `0.7784` n `170`; fx avg `-0.0478` n `6`; index avg `0.0348` n `27`; metal avg `0.265` n `21`; unknown avg `3.0155` n `1220`
- 24h: commodity avg `0.8027` n `13`; crypto_alt avg `0.5926` n `240`; crypto_major avg `0.9975` n `8`; equity avg `5.0484` n `170`; fx avg `-0.2111` n `6`; index avg `0.4489` n `27`; metal avg `0.2554` n `21`; unknown avg `3.0117` n `1103`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1639`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0529`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.052`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0458`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.044`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0314`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.031`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0295`, n `668`, weak_sample_signal
