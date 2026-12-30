# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T22:37:27.772328+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0062` n `13`; crypto_alt avg `-0.2826` n `240`; crypto_major avg `-0.3124` n `8`; equity avg `-0.0692` n `206`; fx avg `0.0` n `6`; index avg `-0.0055` n `27`; metal avg `-0.0178` n `21`; unknown avg `-0.0281` n `1509`
- 1h: commodity avg `-0.002` n `13`; crypto_alt avg `0.8502` n `240`; crypto_major avg `0.6816` n `8`; equity avg `0.1323` n `206`; fx avg `0.0258` n `6`; index avg `-0.0053` n `27`; metal avg `0.0293` n `21`; unknown avg `0.4001` n `1461`
- 4h: commodity avg `0.1606` n `13`; crypto_alt avg `0.9695` n `240`; crypto_major avg `1.3293` n `8`; equity avg `0.1417` n `206`; fx avg `0.0048` n `6`; index avg `-0.0079` n `27`; metal avg `0.04` n `21`; unknown avg `1.0893` n `1205`
- 24h: commodity avg `-0.4967` n `13`; crypto_alt avg `2.1685` n `240`; crypto_major avg `1.4731` n `8`; equity avg `-0.5444` n `206`; fx avg `-0.061` n `6`; index avg `-0.1097` n `27`; metal avg `-0.2165` n `21`; unknown avg `1.3361` n `1158`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1841`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1732`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1433`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1365`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1331`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1292`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1109`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1101`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1031`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
