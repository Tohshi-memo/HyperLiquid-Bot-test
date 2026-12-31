# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T02:37:53.287207+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.2139` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `2.1601` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_commodity_crypto_divergence: score `2.0244` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0231` n `13`; crypto_alt avg `-0.1141` n `240`; crypto_major avg `-0.1124` n `8`; equity avg `0.0109` n `206`; fx avg `0.0056` n `6`; index avg `0.0076` n `27`; metal avg `0.0407` n `21`; unknown avg `0.6097` n `1509`
- 1h: commodity avg `-0.0453` n `13`; crypto_alt avg `-0.1779` n `240`; crypto_major avg `-0.0116` n `8`; equity avg `0.0525` n `206`; fx avg `-0.0457` n `6`; index avg `0.0241` n `27`; metal avg `0.1542` n `21`; unknown avg `0.2744` n `1483`
- 4h: commodity avg `0.3526` n `13`; crypto_alt avg `1.8607` n `240`; crypto_major avg `2.377` n `8`; equity avg `0.2169` n `206`; fx avg `-0.0935` n `6`; index avg `0.0214` n `27`; metal avg `0.1631` n `21`; unknown avg `3.3272` n `1405`
- 24h: commodity avg `0.0038` n `13`; crypto_alt avg `4.174` n `240`; crypto_major avg `4.0029` n `8`; equity avg `-0.5644` n `206`; fx avg `-0.2015` n `6`; index avg `-0.1362` n `27`; metal avg `-0.038` n `21`; unknown avg `2.5544` n `1102`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1745`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.167`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1429`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1366`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1364`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1328`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1103`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1002`, n `668`, weak_sample_signal
