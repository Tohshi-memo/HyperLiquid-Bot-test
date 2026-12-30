# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T14:37:35.244278+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1765` n `13`; crypto_alt avg `-0.1973` n `240`; crypto_major avg `-0.3229` n `8`; equity avg `-0.5734` n `206`; fx avg `0.0176` n `6`; index avg `-0.0542` n `27`; metal avg `0.05` n `21`; unknown avg `3.9241` n `1510`
- 1h: commodity avg `-0.1354` n `13`; crypto_alt avg `0.1794` n `240`; crypto_major avg `0.2868` n `8`; equity avg `-0.5244` n `206`; fx avg `0.0161` n `6`; index avg `-0.0573` n `27`; metal avg `0.1558` n `21`; unknown avg `3.7807` n `1478`
- 4h: commodity avg `0.0143` n `13`; crypto_alt avg `0.5944` n `240`; crypto_major avg `0.6415` n `8`; equity avg `-0.2221` n `206`; fx avg `0.021` n `6`; index avg `-0.0192` n `27`; metal avg `0.0921` n `21`; unknown avg `2.894` n `1466`
- 24h: commodity avg `-0.9037` n `13`; crypto_alt avg `2.1672` n `240`; crypto_major avg `0.497` n `8`; equity avg `-1.506` n `206`; fx avg `-0.1935` n `6`; index avg `-0.0968` n `27`; metal avg `-0.3533` n `21`; unknown avg `0.8004` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1688`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1572`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1178`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.109`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
