# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T01:22:30.979078+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0002` n `13`; crypto_alt avg `-0.0676` n `240`; crypto_major avg `-0.145` n `8`; equity avg `-0.0067` n `212`; fx avg `0.0011` n `6`; index avg `-0.0039` n `27`; metal avg `-0.0103` n `21`; unknown avg `0.0708` n `1507`
- 1h: commodity avg `-0.0078` n `13`; crypto_alt avg `-0.0553` n `240`; crypto_major avg `-0.359` n `8`; equity avg `0.0454` n `212`; fx avg `0.0003` n `6`; index avg `-0.004` n `27`; metal avg `-0.0285` n `21`; unknown avg `0.1571` n `1477`
- 4h: commodity avg `0.0094` n `13`; crypto_alt avg `0.1365` n `240`; crypto_major avg `-0.4933` n `8`; equity avg `-0.0999` n `212`; fx avg `0.0261` n `6`; index avg `-0.0097` n `27`; metal avg `-0.0437` n `21`; unknown avg `2.3836` n `1340`
- 24h: commodity avg `0.5152` n `13`; crypto_alt avg `-2.5283` n `240`; crypto_major avg `-2.7041` n `8`; equity avg `-1.3431` n `212`; fx avg `-0.0664` n `6`; index avg `-0.1262` n `27`; metal avg `1.2322` n `21`; unknown avg `0.1601` n `1071`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1409`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1366`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1344`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1263`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.126`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1132`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
