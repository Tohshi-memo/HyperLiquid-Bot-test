# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T06:22:30.443505+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0103` n `13`; crypto_alt avg `0.1017` n `240`; crypto_major avg `0.2819` n `8`; equity avg `0.0035` n `188`; fx avg `0.0064` n `6`; index avg `0.0047` n `27`; metal avg `-0.0398` n `21`; unknown avg `0.9071` n `1294`
- 1h: commodity avg `0.0338` n `13`; crypto_alt avg `-0.5129` n `240`; crypto_major avg `-0.7615` n `8`; equity avg `-0.3707` n `188`; fx avg `0.0139` n `6`; index avg `-0.0166` n `27`; metal avg `-0.0218` n `21`; unknown avg `0.2676` n `1260`
- 4h: commodity avg `0.0288` n `13`; crypto_alt avg `-0.7873` n `240`; crypto_major avg `-1.0131` n `8`; equity avg `-1.2502` n `188`; fx avg `0.0069` n `6`; index avg `-0.0906` n `27`; metal avg `-0.1819` n `21`; unknown avg `1.3347` n `1230`
- 24h: commodity avg `0.3462` n `13`; crypto_alt avg `-3.1136` n `240`; crypto_major avg `-2.6848` n `8`; equity avg `-2.3801` n `187`; fx avg `0.0436` n `6`; index avg `-0.1994` n `27`; metal avg `-0.4665` n `21`; unknown avg `0.7061` n `798`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1215`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1016`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0755`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0721`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
