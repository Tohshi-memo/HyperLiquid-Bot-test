# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T00:22:38.624780+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.5367` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.2871` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.2067` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.021` n `13`; crypto_alt avg `0.3065` n `240`; crypto_major avg `0.4971` n `8`; equity avg `0.0531` n `206`; fx avg `-0.0035` n `6`; index avg `-0.006` n `27`; metal avg `0.0078` n `21`; unknown avg `1.2058` n `1501`
- 1h: commodity avg `0.0106` n `13`; crypto_alt avg `0.6572` n `240`; crypto_major avg `0.9` n `8`; equity avg `0.1245` n `206`; fx avg `-0.035` n `6`; index avg `-0.0048` n `27`; metal avg `-0.0023` n `21`; unknown avg `1.9638` n `1447`
- 4h: commodity avg `0.2159` n `13`; crypto_alt avg `1.9418` n `240`; crypto_major avg `2.503` n `8`; equity avg `0.2963` n `206`; fx avg `-0.0355` n `6`; index avg `-0.0137` n `27`; metal avg `-0.0337` n `21`; unknown avg `5.9566` n `1177`
- 24h: commodity avg `-0.4803` n `13`; crypto_alt avg `2.7717` n `240`; crypto_major avg `2.4819` n `8`; equity avg `-0.4576` n `206`; fx avg `-0.1399` n `6`; index avg `-0.1144` n `27`; metal avg `-0.2197` n `21`; unknown avg `3.5076` n `1134`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1844`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1753`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.144`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1375`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1358`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1293`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1113`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
