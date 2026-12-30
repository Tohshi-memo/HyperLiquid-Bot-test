# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T08:37:44.325259+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0101` n `13`; crypto_alt avg `0.1455` n `240`; crypto_major avg `0.173` n `8`; equity avg `0.0035` n `206`; fx avg `-0.0263` n `6`; index avg `0.0008` n `27`; metal avg `-0.0254` n `21`; unknown avg `-0.2183` n `1506`
- 1h: commodity avg `-0.0419` n `13`; crypto_alt avg `0.328` n `240`; crypto_major avg `0.3605` n `8`; equity avg `-0.0958` n `206`; fx avg `-0.0472` n `6`; index avg `-0.0348` n `27`; metal avg `-0.0609` n `21`; unknown avg `1.7606` n `1440`
- 4h: commodity avg `-0.2229` n `13`; crypto_alt avg `1.8185` n `240`; crypto_major avg `1.3785` n `8`; equity avg `0.2383` n `206`; fx avg `-0.1122` n `6`; index avg `-0.0207` n `27`; metal avg `0.1367` n `21`; unknown avg `117.7667` n `1402`
- 24h: commodity avg `-0.9026` n `13`; crypto_alt avg `1.4976` n `240`; crypto_major avg `-0.4596` n `8`; equity avg `-1.4698` n `206`; fx avg `-0.1954` n `6`; index avg `-0.1275` n `27`; metal avg `-0.7389` n `21`; unknown avg `1.3846` n `1071`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.168`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1568`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.137`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1292`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1157`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0963`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0878`, n `668`, weak_sample_signal
