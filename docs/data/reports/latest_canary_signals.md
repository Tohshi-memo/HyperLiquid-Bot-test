# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T17:52:32.250957+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0095` n `13`; crypto_alt avg `0.1428` n `240`; crypto_major avg `0.167` n `8`; equity avg `0.0184` n `170`; fx avg `0.0` n `6`; index avg `0.0047` n `27`; metal avg `-0.0022` n `21`; unknown avg `0.6836` n `1288`
- 1h: commodity avg `-0.008` n `13`; crypto_alt avg `-0.7052` n `240`; crypto_major avg `-0.9471` n `8`; equity avg `-0.162` n `170`; fx avg `0.0005` n `6`; index avg `-0.0156` n `27`; metal avg `-0.0169` n `21`; unknown avg `0.1628` n `1266`
- 4h: commodity avg `-0.0054` n `13`; crypto_alt avg `-0.6593` n `240`; crypto_major avg `-0.9908` n `8`; equity avg `-0.187` n `170`; fx avg `0.013` n `6`; index avg `-0.0269` n `27`; metal avg `-0.0199` n `21`; unknown avg `0.9451` n `1240`
- 24h: commodity avg `-0.2135` n `13`; crypto_alt avg `1.535` n `240`; crypto_major avg `2.3196` n `8`; equity avg `1.1263` n `170`; fx avg `0.0527` n `6`; index avg `0.0325` n `27`; metal avg `0.0664` n `21`; unknown avg `25.3445` n `939`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1158`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0712`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0644`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0606`, n `668`, weak_sample_signal
