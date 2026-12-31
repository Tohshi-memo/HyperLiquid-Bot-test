# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T12:52:46.418677+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.04` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0516` n `13`; crypto_alt avg `0.1088` n `240`; crypto_major avg `0.123` n `8`; equity avg `-0.1936` n `209`; fx avg `0.0014` n `6`; index avg `-0.0268` n `27`; metal avg `0.0066` n `21`; unknown avg `0.2657` n `1509`
- 1h: commodity avg `-0.0949` n `13`; crypto_alt avg `0.2162` n `240`; crypto_major avg `0.342` n `8`; equity avg `-0.2416` n `209`; fx avg `-0.0101` n `6`; index avg `-0.0207` n `27`; metal avg `-0.0711` n `21`; unknown avg `0.8736` n `1465`
- 4h: commodity avg `0.1367` n `13`; crypto_alt avg `0.1348` n `240`; crypto_major avg `0.7011` n `8`; equity avg `-0.1808` n `209`; fx avg `0.0277` n `6`; index avg `-0.0085` n `27`; metal avg `0.0094` n `21`; unknown avg `3.4604` n `1447`
- 24h: commodity avg `0.7344` n `13`; crypto_alt avg `1.9468` n `240`; crypto_major avg `3.6047` n `8`; equity avg `-1.9225` n `209`; fx avg `-0.0702` n `6`; index avg `-0.255` n `27`; metal avg `1.1436` n `21`; unknown avg `17.8052` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.164`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1626`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1379`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1348`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1169`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1007`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0998`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
