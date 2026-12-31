# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T00:37:35.361700+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `3.1937` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.9643` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.9565` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0042` n `13`; crypto_alt avg `0.6207` n `240`; crypto_major avg `0.5077` n `8`; equity avg `0.0747` n `206`; fx avg `0.0116` n `6`; index avg `0.0047` n `27`; metal avg `0.0006` n `21`; unknown avg `0.835` n `1501`
- 1h: commodity avg `-0.0087` n `13`; crypto_alt avg `1.0659` n `240`; crypto_major avg `1.077` n `8`; equity avg `0.0392` n `206`; fx avg `-0.0203` n `6`; index avg `-0.0217` n `27`; metal avg `-0.0182` n `21`; unknown avg `1.5733` n `1441`
- 4h: commodity avg `0.1976` n `13`; crypto_alt avg `2.5443` n `240`; crypto_major avg `3.1619` n `8`; equity avg `0.2054` n `206`; fx avg `-0.0199` n `6`; index avg `-0.0281` n `27`; metal avg `-0.0318` n `21`; unknown avg `7.0312` n `1169`
- 24h: commodity avg `-0.4896` n `13`; crypto_alt avg `3.311` n `240`; crypto_major avg `2.9133` n `8`; equity avg `-0.497` n `206`; fx avg `-0.1305` n `6`; index avg `-0.153` n `27`; metal avg `-0.2284` n `21`; unknown avg `4.4694` n `1126`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.183`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1743`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1448`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1374`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1302`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1115`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0975`, n `668`, weak_sample_signal
