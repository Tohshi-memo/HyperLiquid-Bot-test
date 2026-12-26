# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T22:37:34.820839+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0052` n `13`; crypto_alt avg `-0.0626` n `240`; crypto_major avg `-0.0843` n `8`; equity avg `0.0229` n `206`; fx avg `0.0104` n `6`; index avg `0.0001` n `27`; metal avg `0.0015` n `21`; unknown avg `-0.0795` n `1371`
- 1h: commodity avg `0.0114` n `13`; crypto_alt avg `0.1296` n `240`; crypto_major avg `-0.1872` n `8`; equity avg `0.016` n `206`; fx avg `0.0109` n `6`; index avg `0.0` n `27`; metal avg `-0.0061` n `21`; unknown avg `0.0523` n `1347`
- 4h: commodity avg `-0.0002` n `13`; crypto_alt avg `-0.4565` n `240`; crypto_major avg `-0.9544` n `8`; equity avg `0.2068` n `206`; fx avg `-0.0038` n `6`; index avg `0.003` n `27`; metal avg `-0.013` n `21`; unknown avg `1.1741` n `1243`
- 24h: commodity avg `-0.1322` n `13`; crypto_alt avg `-1.0022` n `240`; crypto_major avg `-1.7101` n `8`; equity avg `0.0773` n `203`; fx avg `0.0421` n `6`; index avg `-0.013` n `27`; metal avg `-0.0317` n `21`; unknown avg `111.3222` n `1041`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0739`, n `668`, weak_sample_signal
