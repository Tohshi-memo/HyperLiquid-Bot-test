# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T11:37:42.647053+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0066` n `13`; crypto_alt avg `-0.0594` n `240`; crypto_major avg `-0.0938` n `8`; equity avg `0.0761` n `206`; fx avg `0.0008` n `6`; index avg `0.0024` n `27`; metal avg `0.0027` n `21`; unknown avg `0.1844` n `1371`
- 1h: commodity avg `0.0077` n `13`; crypto_alt avg `-0.1998` n `240`; crypto_major avg `-0.1476` n `8`; equity avg `-0.0926` n `206`; fx avg `-0.003` n `6`; index avg `-0.0006` n `27`; metal avg `0.0004` n `21`; unknown avg `0.2755` n `1349`
- 4h: commodity avg `0.0128` n `13`; crypto_alt avg `0.0632` n `240`; crypto_major avg `-0.0904` n `8`; equity avg `-0.0411` n `206`; fx avg `0.0073` n `6`; index avg `0.0064` n `27`; metal avg `0.008` n `21`; unknown avg `249.8235` n `1305`
- 24h: commodity avg `-0.052` n `13`; crypto_alt avg `0.0966` n `240`; crypto_major avg `0.293` n `8`; equity avg `0.4714` n `203`; fx avg `-0.0129` n `6`; index avg `0.0134` n `27`; metal avg `0.0506` n `21`; unknown avg `1.7249` n `1051`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
