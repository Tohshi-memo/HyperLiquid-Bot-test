# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T02:52:34.620413+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.4543` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.3348` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `1.9498` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0117` n `13`; crypto_alt avg `0.2465` n `240`; crypto_major avg `0.4046` n `8`; equity avg `0.2464` n `206`; fx avg `0.0127` n `6`; index avg `0.0354` n `27`; metal avg `0.6786` n `21`; unknown avg `0.2979` n `1507`
- 1h: commodity avg `0.091` n `13`; crypto_alt avg `0.4284` n `240`; crypto_major avg `0.516` n `8`; equity avg `0.2757` n `206`; fx avg `-0.0232` n `6`; index avg `0.0528` n `27`; metal avg `0.7665` n `21`; unknown avg `-0.1922` n `1485`
- 4h: commodity avg `0.3437` n `13`; crypto_alt avg `2.2139` n `240`; crypto_major avg `2.798` n `8`; equity avg `0.4632` n `206`; fx avg `-0.081` n `6`; index avg `0.0559` n `27`; metal avg `0.8482` n `21`; unknown avg `3.6364` n `1407`
- 24h: commodity avg `-0.0994` n `13`; crypto_alt avg `4.1843` n `240`; crypto_major avg `4.0851` n `8`; equity avg `-0.2535` n `206`; fx avg `-0.1931` n `6`; index avg `-0.0884` n `27`; metal avg `0.5989` n `21`; unknown avg `1.3908` n `1102`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1748`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1671`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1374`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1327`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1324`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1278`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1143`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1002`, n `668`, weak_sample_signal
