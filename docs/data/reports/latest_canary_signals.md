# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T15:52:31.103334+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0052` n `13`; crypto_alt avg `0.0015` n `240`; crypto_major avg `0.0237` n `8`; equity avg `0.0087` n `212`; fx avg `0.0022` n `6`; index avg `0.0028` n `27`; metal avg `0.0107` n `21`; unknown avg `5.2967` n `1503`
- 1h: commodity avg `-0.007` n `13`; crypto_alt avg `0.0845` n `240`; crypto_major avg `0.1489` n `8`; equity avg `0.0535` n `212`; fx avg `0.0068` n `6`; index avg `-0.0059` n `27`; metal avg `0.0203` n `21`; unknown avg `5.7166` n `1481`
- 4h: commodity avg `-0.0604` n `13`; crypto_alt avg `-0.0128` n `240`; crypto_major avg `-0.2093` n `8`; equity avg `-0.0438` n `212`; fx avg `0.0086` n `6`; index avg `-0.0327` n `27`; metal avg `-0.0223` n `21`; unknown avg `4.4611` n `1465`
- 24h: commodity avg `-0.2102` n `13`; crypto_alt avg `1.3166` n `240`; crypto_major avg `-0.043` n `8`; equity avg `0.1968` n `212`; fx avg `-0.002` n `6`; index avg `-0.0315` n `27`; metal avg `-0.2307` n `21`; unknown avg `0.0887` n `1060`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1481`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1445`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1369`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.135`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1309`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1231`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1221`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
