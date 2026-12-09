# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T17:07:36.895912+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.33` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0069` n `13`; crypto_alt avg `-0.0587` n `240`; crypto_major avg `0.0135` n `8`; equity avg `-0.1489` n `169`; fx avg `-0.0038` n `6`; index avg `-0.0118` n `27`; metal avg `-0.0296` n `21`; unknown avg `0.2793` n `1282`
- 1h: commodity avg `-0.0644` n `13`; crypto_alt avg `-0.6018` n `240`; crypto_major avg `-0.5199` n `8`; equity avg `-0.6924` n `169`; fx avg `-0.0112` n `6`; index avg `-0.069` n `27`; metal avg `-0.0467` n `21`; unknown avg `0.6432` n `1258`
- 4h: commodity avg `-0.03` n `13`; crypto_alt avg `0.3908` n `240`; crypto_major avg `0.921` n `8`; equity avg `1.5279` n `169`; fx avg `-0.026` n `6`; index avg `0.0915` n `27`; metal avg `0.1747` n `21`; unknown avg `1.7385` n `1242`
- 24h: commodity avg `-0.2622` n `13`; crypto_alt avg `1.2882` n `240`; crypto_major avg `5.5168` n `8`; equity avg `2.2433` n `169`; fx avg `0.0938` n `6`; index avg `0.1559` n `27`; metal avg `0.293` n `21`; unknown avg `2.7556` n `1078`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1373`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1159`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1005`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
