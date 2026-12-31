# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T05:22:29.983991+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0239` n `13`; crypto_alt avg `-0.2005` n `240`; crypto_major avg `-0.1025` n `8`; equity avg `-0.126` n `206`; fx avg `-0.0024` n `6`; index avg `-0.0151` n `27`; metal avg `-0.1107` n `21`; unknown avg `1.8061` n `1507`
- 1h: commodity avg `-0.0067` n `13`; crypto_alt avg `0.0872` n `240`; crypto_major avg `-0.0124` n `8`; equity avg `-0.1243` n `206`; fx avg `-0.001` n `6`; index avg `-0.022` n `27`; metal avg `-0.0892` n `21`; unknown avg `1.6472` n `1479`
- 4h: commodity avg `0.1103` n `13`; crypto_alt avg `0.039` n `240`; crypto_major avg `-0.0146` n `8`; equity avg `-0.0222` n `206`; fx avg `-0.0506` n `6`; index avg `0.0233` n `27`; metal avg `1.3087` n `21`; unknown avg `2.1713` n `1457`
- 24h: commodity avg `0.0432` n `13`; crypto_alt avg `2.821` n `240`; crypto_major avg `3.1901` n `8`; equity avg `-0.9713` n `206`; fx avg `-0.1662` n `6`; index avg `-0.1811` n `27`; metal avg `0.9575` n `21`; unknown avg `161.806` n `1098`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1746`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1675`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1383`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1327`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1215`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1093`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1081`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1064`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0999`, n `668`, weak_sample_signal
