# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T02:07:37.289374+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.6704` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `2.6288` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_commodity_crypto_divergence: score `2.5005` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0457` n `13`; crypto_alt avg `-0.0733` n `240`; crypto_major avg `-0.0524` n `8`; equity avg `-0.0836` n `206`; fx avg `-0.0309` n `6`; index avg `-0.0024` n `27`; metal avg `0.0623` n `21`; unknown avg `0.2237` n `1485`
- 1h: commodity avg `0.1487` n `13`; crypto_alt avg `-0.7564` n `240`; crypto_major avg `-0.6541` n `8`; equity avg `-0.1445` n `206`; fx avg `-0.0344` n `6`; index avg `0.0034` n `27`; metal avg `0.2227` n `21`; unknown avg `2.1` n `1485`
- 4h: commodity avg `0.311` n `13`; crypto_alt avg `2.202` n `240`; crypto_major avg `2.8115` n `8`; equity avg `0.1827` n `206`; fx avg `-0.0829` n `6`; index avg `0.0032` n `27`; metal avg `0.1411` n `21`; unknown avg `5.3158` n `1407`
- 24h: commodity avg `-0.0172` n `13`; crypto_alt avg `3.9074` n `240`; crypto_major avg `3.635` n `8`; equity avg `-0.6205` n `206`; fx avg `-0.2062` n `6`; index avg `-0.1545` n `27`; metal avg `-0.009` n `21`; unknown avg `2.0761` n `1102`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1751`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1674`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1457`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1365`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1361`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1326`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1064`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0978`, n `668`, weak_sample_signal
