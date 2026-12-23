# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T21:52:54.922025+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0225` n `13`; crypto_alt avg `-0.0998` n `240`; crypto_major avg `-0.044` n `8`; equity avg `-0.0331` n `196`; fx avg `0.0029` n `6`; index avg `0.0049` n `27`; metal avg `0.0352` n `21`; unknown avg `0.4073` n `1368`
- 1h: commodity avg `-0.0747` n `13`; crypto_alt avg `-0.3656` n `240`; crypto_major avg `-0.3056` n `8`; equity avg `0.3105` n `196`; fx avg `-0.0108` n `6`; index avg `0.0387` n `27`; metal avg `0.0668` n `21`; unknown avg `8.9551` n `1186`
- 4h: commodity avg `0.0302` n `13`; crypto_alt avg `0.1616` n `240`; crypto_major avg `0.1323` n `8`; equity avg `1.0661` n `196`; fx avg `0.0135` n `6`; index avg `0.1198` n `27`; metal avg `0.1576` n `21`; unknown avg `5.5085` n `1174`
- 24h: commodity avg `-0.796` n `13`; crypto_alt avg `-0.982` n `240`; crypto_major avg `-2.166` n `8`; equity avg `1.3929` n `196`; fx avg `-0.0716` n `6`; index avg `0.178` n `27`; metal avg `0.378` n `21`; unknown avg `3.78` n `1108`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1405`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1052`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1017`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
