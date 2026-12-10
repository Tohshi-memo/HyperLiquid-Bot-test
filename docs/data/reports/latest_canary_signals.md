# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T14:37:30.471913+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0894` n `13`; crypto_alt avg `0.1035` n `240`; crypto_major avg `-0.21` n `8`; equity avg `1.2321` n `169`; fx avg `-0.0238` n `6`; index avg `0.1803` n `27`; metal avg `0.0064` n `21`; unknown avg `1.9214` n `1272`
- 1h: commodity avg `0.2524` n `13`; crypto_alt avg `-0.1906` n `240`; crypto_major avg `0.1212` n `8`; equity avg `0.7447` n `169`; fx avg `-0.0516` n `6`; index avg `0.1296` n `27`; metal avg `-0.1147` n `21`; unknown avg `335.3001` n `1260`
- 4h: commodity avg `0.6008` n `13`; crypto_alt avg `0.471` n `240`; crypto_major avg `0.7635` n `8`; equity avg `1.0121` n `169`; fx avg `-0.0965` n `6`; index avg `0.1333` n `27`; metal avg `0.0176` n `21`; unknown avg `0.6154` n `1244`
- 24h: commodity avg `0.0406` n `13`; crypto_alt avg `0.0513` n `240`; crypto_major avg `-1.4235` n `8`; equity avg `0.6791` n `169`; fx avg `-0.1435` n `6`; index avg `0.0445` n `27`; metal avg `-0.1938` n `21`; unknown avg `79.4456` n `1072`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1494`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0644`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0633`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0595`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0485`, n `668`, weak_sample_signal
