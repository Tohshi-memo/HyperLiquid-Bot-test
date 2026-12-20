# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T13:37:49.623070+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0043` n `13`; crypto_alt avg `0.2694` n `240`; crypto_major avg `0.1836` n `8`; equity avg `0.0682` n `170`; fx avg `0.0035` n `6`; index avg `0.0016` n `27`; metal avg `0.0172` n `21`; unknown avg `0.0374` n `1285`
- 1h: commodity avg `0.0224` n `13`; crypto_alt avg `1.3405` n `240`; crypto_major avg `1.3557` n `8`; equity avg `0.2661` n `170`; fx avg `0.0047` n `6`; index avg `0.0144` n `27`; metal avg `0.0337` n `21`; unknown avg `1.2389` n `1267`
- 4h: commodity avg `0.0223` n `13`; crypto_alt avg `0.5986` n `240`; crypto_major avg `1.2679` n `8`; equity avg `0.0733` n `170`; fx avg `0.0028` n `6`; index avg `0.0001` n `27`; metal avg `0.0378` n `21`; unknown avg `0.3039` n `1257`
- 24h: commodity avg `0.0557` n `13`; crypto_alt avg `0.0236` n `240`; crypto_major avg `0.9384` n `8`; equity avg `-0.2928` n `170`; fx avg `0.0019` n `6`; index avg `-0.0319` n `27`; metal avg `0.0078` n `21`; unknown avg `0.0906` n `986`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0565`, n `668`, weak_sample_signal
