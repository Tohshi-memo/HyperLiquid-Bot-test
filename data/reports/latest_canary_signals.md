# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T01:22:29.725029+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0099` n `13`; crypto_alt avg `0.1758` n `240`; crypto_major avg `0.2572` n `8`; equity avg `0.0103` n `198`; fx avg `-0.0013` n `6`; index avg `-0.0042` n `27`; metal avg `0.0084` n `21`; unknown avg `0.3802` n `1372`
- 1h: commodity avg `-0.022` n `13`; crypto_alt avg `0.3982` n `240`; crypto_major avg `0.3643` n `8`; equity avg `-0.0103` n `198`; fx avg `-0.0022` n `6`; index avg `-0.003` n `27`; metal avg `0.0098` n `21`; unknown avg `0.3182` n `1354`
- 4h: commodity avg `-0.0602` n `13`; crypto_alt avg `0.9519` n `240`; crypto_major avg `0.7223` n `8`; equity avg `0.0675` n `198`; fx avg `0.0224` n `6`; index avg `0.0028` n `27`; metal avg `-0.0363` n `21`; unknown avg `183.5738` n `1284`
- 24h: commodity avg `0.0582` n `13`; crypto_alt avg `0.7516` n `240`; crypto_major avg `0.5473` n `8`; equity avg `-0.3697` n `198`; fx avg `0.0046` n `6`; index avg `-0.0477` n `27`; metal avg `0.044` n `21`; unknown avg `161.0856` n `1076`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.115`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0895`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0722`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
