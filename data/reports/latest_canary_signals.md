# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T03:37:27.977150+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.0866` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.6883` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0542` n `13`; crypto_alt avg `0.1916` n `240`; crypto_major avg `0.1903` n `8`; equity avg `-0.0589` n `170`; fx avg `0.0017` n `6`; index avg `-0.0101` n `27`; metal avg `-0.0548` n `21`; unknown avg `0.311` n `1274`
- 1h: commodity avg `0.1128` n `13`; crypto_alt avg `0.2369` n `240`; crypto_major avg `0.1317` n `8`; equity avg `-0.2493` n `170`; fx avg `0.0067` n `6`; index avg `-0.0402` n `27`; metal avg `0.0103` n `21`; unknown avg `0.1042` n `1260`
- 4h: commodity avg `0.3372` n `13`; crypto_alt avg `2.0433` n `240`; crypto_major avg `2.2818` n `8`; equity avg `0.5935` n `170`; fx avg `-0.0418` n `6`; index avg `0.0155` n `27`; metal avg `0.1952` n `21`; unknown avg `3.1411` n `1244`
- 24h: commodity avg `0.9924` n `13`; crypto_alt avg `0.511` n `240`; crypto_major avg `0.3678` n `8`; equity avg `2.9061` n `170`; fx avg `-0.1567` n `6`; index avg `0.1889` n `27`; metal avg `0.1086` n `21`; unknown avg `1.4926` n `1095`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1699`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.068`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0535`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0464`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0405`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0321`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0309`, n `668`, weak_sample_signal
