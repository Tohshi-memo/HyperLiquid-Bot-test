# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T18:37:32.353569+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0091` n `13`; crypto_alt avg `-0.0181` n `240`; crypto_major avg `0.1008` n `8`; equity avg `-0.0019` n `170`; fx avg `0.007` n `6`; index avg `-0.0022` n `27`; metal avg `0.0027` n `21`; unknown avg `0.4089` n `1288`
- 1h: commodity avg `0.0158` n `13`; crypto_alt avg `0.2142` n `240`; crypto_major avg `0.2354` n `8`; equity avg `-0.0145` n `170`; fx avg `0.0087` n `6`; index avg `0.0061` n `27`; metal avg `0.0019` n `21`; unknown avg `0.03` n `1246`
- 4h: commodity avg `0.0039` n `13`; crypto_alt avg `-0.6536` n `240`; crypto_major avg `-0.9489` n `8`; equity avg `-0.193` n `170`; fx avg `0.0191` n `6`; index avg `-0.0165` n `27`; metal avg `-0.0139` n `21`; unknown avg `0.2978` n `1212`
- 24h: commodity avg `-0.2016` n `13`; crypto_alt avg `1.3596` n `240`; crypto_major avg `2.0837` n `8`; equity avg `0.7766` n `170`; fx avg `0.063` n `6`; index avg `-0.0003` n `27`; metal avg `0.0189` n `21`; unknown avg `26.0284` n `915`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0752`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0722`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0629`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
