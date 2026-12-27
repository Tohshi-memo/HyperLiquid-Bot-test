# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T03:37:49.863848+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0005` n `13`; crypto_alt avg `0.1371` n `240`; crypto_major avg `0.1245` n `8`; equity avg `0.0541` n `206`; fx avg `-0.0062` n `6`; index avg `0.0033` n `27`; metal avg `0.0007` n `21`; unknown avg `0.3467` n `1369`
- 1h: commodity avg `-0.0119` n `13`; crypto_alt avg `0.3256` n `240`; crypto_major avg `0.3677` n `8`; equity avg `0.1069` n `206`; fx avg `-0.0085` n `6`; index avg `0.0002` n `27`; metal avg `0.0063` n `21`; unknown avg `1.9397` n `1345`
- 4h: commodity avg `-0.0137` n `13`; crypto_alt avg `-0.2071` n `240`; crypto_major avg `-0.1173` n `8`; equity avg `0.0523` n `206`; fx avg `-0.0537` n `6`; index avg `-0.0013` n `27`; metal avg `0.0158` n `21`; unknown avg `0.1491` n `1315`
- 24h: commodity avg `-0.0713` n `13`; crypto_alt avg `-1.2208` n `240`; crypto_major avg `-0.434` n `8`; equity avg `0.5419` n `203`; fx avg `-0.0475` n `6`; index avg `-0.0114` n `27`; metal avg `0.0319` n `21`; unknown avg `101.8411` n `1075`

## Correlations

- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0998`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.094`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0886`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
