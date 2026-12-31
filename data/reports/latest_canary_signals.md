# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T01:37:31.687735+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `3.0501` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `2.7884` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_commodity_crypto_divergence: score `2.6915` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0498` n `13`; crypto_alt avg `-0.2877` n `240`; crypto_major avg `-0.6481` n `8`; equity avg `-0.0871` n `206`; fx avg `0.0134` n `6`; index avg `0.0003` n `27`; metal avg `0.0202` n `21`; unknown avg `1.3195` n `1509`
- 1h: commodity avg `0.4144` n `13`; crypto_alt avg `0.7665` n `240`; crypto_major avg `0.7526` n `8`; equity avg `0.0957` n `206`; fx avg `-0.0053` n `6`; index avg `0.0149` n `27`; metal avg `0.0598` n `21`; unknown avg `1.5155` n `1459`
- 4h: commodity avg `0.3965` n `13`; crypto_alt avg `2.9329` n `240`; crypto_major avg `3.088` n `8`; equity avg `0.2996` n `206`; fx avg `-0.0221` n `6`; index avg `-0.0081` n `27`; metal avg `0.0379` n `21`; unknown avg `5.8922` n `1381`
- 24h: commodity avg `-0.022` n `13`; crypto_alt avg `4.0937` n `240`; crypto_major avg `3.5338` n `8`; equity avg `-0.755` n `206`; fx avg `-0.149` n `6`; index avg `-0.1704` n `27`; metal avg `-0.1841` n `21`; unknown avg `4.319` n `1102`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1764`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1684`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1479`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.137`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1364`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1329`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.098`, n `668`, weak_sample_signal
