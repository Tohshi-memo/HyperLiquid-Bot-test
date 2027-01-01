# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T06:37:31.192252+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.46` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0094` n `13`; crypto_alt avg `0.4104` n `240`; crypto_major avg `0.2789` n `8`; equity avg `0.0059` n `212`; fx avg `-0.0034` n `6`; index avg `-0.0032` n `27`; metal avg `0.0051` n `21`; unknown avg `0.5879` n `1501`
- 1h: commodity avg `0.0029` n `13`; crypto_alt avg `0.5541` n `240`; crypto_major avg `0.4981` n `8`; equity avg `-0.029` n `212`; fx avg `-0.0069` n `6`; index avg `0.0012` n `27`; metal avg `0.0089` n `21`; unknown avg `0.2848` n `1457`
- 4h: commodity avg `-0.0083` n `13`; crypto_alt avg `0.4596` n `240`; crypto_major avg `0.4348` n `8`; equity avg `0.1643` n `212`; fx avg `-0.0109` n `6`; index avg `0.0298` n `27`; metal avg `0.01` n `21`; unknown avg `3.9584` n `1437`
- 24h: commodity avg `0.3814` n `13`; crypto_alt avg `-1.9776` n `240`; crypto_major avg `-2.2678` n `8`; equity avg `-0.8764` n `212`; fx avg `0.0101` n `6`; index avg `-0.0933` n `27`; metal avg `0.0452` n `21`; unknown avg `0.204` n `1063`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1424`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1374`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1342`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.125`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1237`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
