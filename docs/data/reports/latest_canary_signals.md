# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T03:37:24.885165+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1074` n `13`; crypto_alt avg `0.0542` n `239`; crypto_major avg `0.0384` n `8`; equity avg `-0.3445` n `168`; fx avg `0.0002` n `6`; index avg `-0.0423` n `27`; metal avg `0.0735` n `21`; unknown avg `13.8174` n `1265`
- 1h: commodity avg `0.2235` n `13`; crypto_alt avg `0.0581` n `239`; crypto_major avg `0.1313` n `8`; equity avg `-0.3681` n `168`; fx avg `-0.0107` n `6`; index avg `-0.0351` n `27`; metal avg `0.0241` n `21`; unknown avg `0.993` n `1259`
- 4h: commodity avg `0.3171` n `13`; crypto_alt avg `1.3545` n `239`; crypto_major avg `1.2763` n `8`; equity avg `0.3906` n `168`; fx avg `0.0012` n `6`; index avg `0.0847` n `27`; metal avg `-0.0246` n `21`; unknown avg `1.4544` n `1209`
- 24h: commodity avg `-0.2686` n `13`; crypto_alt avg `2.8156` n `239`; crypto_major avg `1.8563` n `8`; equity avg `2.6004` n `168`; fx avg `-0.1884` n `6`; index avg `0.2829` n `27`; metal avg `-0.5175` n `21`; unknown avg `101.645` n `1047`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0793`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0579`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0561`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0537`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0515`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0476`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.047`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0469`, n `668`, weak_sample_signal
