# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T15:07:42.573399+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.78` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `3.1655` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.9939` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0104` n `13`; crypto_alt avg `-0.0534` n `240`; crypto_major avg `-0.0478` n `8`; equity avg `0.6559` n `169`; fx avg `0.0061` n `6`; index avg `0.0399` n `27`; metal avg `0.0269` n `21`; unknown avg `0.229` n `1260`
- 1h: commodity avg `0.1544` n `13`; crypto_alt avg `1.2535` n `240`; crypto_major avg `1.6085` n `8`; equity avg `2.002` n `169`; fx avg `-0.0024` n `6`; index avg `0.1517` n `27`; metal avg `0.1638` n `21`; unknown avg `50.7866` n `1256`
- 4h: commodity avg `0.4094` n `13`; crypto_alt avg `2.0667` n `240`; crypto_major avg `3.4033` n `8`; equity avg `3.0052` n `169`; fx avg `0.0412` n `6`; index avg `0.2352` n `27`; metal avg `0.2378` n `21`; unknown avg `1.6349` n `1242`
- 24h: commodity avg `0.0281` n `13`; crypto_alt avg `1.4636` n `240`; crypto_major avg `5.7894` n `8`; equity avg `2.5524` n `169`; fx avg `0.1824` n `6`; index avg `0.1884` n `27`; metal avg `0.2588` n `21`; unknown avg `0.9048` n `1074`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1787`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1531`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1474`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0963`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0923`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
