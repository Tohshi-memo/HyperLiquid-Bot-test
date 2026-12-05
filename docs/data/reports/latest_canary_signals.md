# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T17:07:29.912104+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.9457` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.873` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_commodity_crypto_divergence: score `2.4693` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `2.4486` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- polymarket_volume_spike: score `2.33` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `2.2643` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_equity_divergence: score `2.059` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0018` n `13`; crypto_alt avg `0.9914` n `240`; crypto_major avg `0.8362` n `8`; equity avg `0.1636` n `169`; fx avg `-0.0031` n `6`; index avg `0.0157` n `27`; metal avg `-0.0008` n `21`; unknown avg `5.8857` n `1243`
- 1h: commodity avg `-0.0007` n `13`; crypto_alt avg `2.5896` n `240`; crypto_major avg `2.4686` n `8`; equity avg `0.4096` n `169`; fx avg `-0.001` n `6`; index avg `0.0395` n `27`; metal avg `0.02` n `21`; unknown avg `3.6666` n `1243`
- 4h: commodity avg `-0.0103` n `13`; crypto_alt avg `3.2757` n `240`; crypto_major avg `2.9354` n `8`; equity avg `0.6711` n `169`; fx avg `0.0285` n `6`; index avg `0.075` n `27`; metal avg `0.0624` n `21`; unknown avg `1.6289` n `1221`
- 24h: commodity avg `-0.12` n `13`; crypto_alt avg `-10.6109` n `240`; crypto_major avg `-11.6416` n `8`; equity avg `-2.1417` n `169`; fx avg `-0.0314` n `6`; index avg `-0.2035` n `27`; metal avg `-0.0528` n `21`; unknown avg `188.4416` n `1059`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1094`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1042`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0886`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0823`, n `668`, weak_sample_signal
