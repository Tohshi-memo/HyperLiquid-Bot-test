# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T16:37:38.653896+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.07` n `13`; crypto_alt avg `-0.2061` n `240`; crypto_major avg `-0.1728` n `8`; equity avg `-0.0669` n `188`; fx avg `-0.0025` n `6`; index avg `-0.0138` n `27`; metal avg `0.0019` n `21`; unknown avg `0.1673` n `1294`
- 1h: commodity avg `-0.0929` n `13`; crypto_alt avg `-0.2387` n `240`; crypto_major avg `0.0708` n `8`; equity avg `-0.0523` n `188`; fx avg `-0.0122` n `6`; index avg `-0.0315` n `27`; metal avg `0.0638` n `21`; unknown avg `0.5258` n `1256`
- 4h: commodity avg `0.2352` n `13`; crypto_alt avg `-1.0998` n `240`; crypto_major avg `-0.2613` n `8`; equity avg `-0.8199` n `187`; fx avg `-0.0022` n `6`; index avg `-0.1268` n `27`; metal avg `-0.1002` n `21`; unknown avg `0.198` n `1256`
- 24h: commodity avg `0.0671` n `13`; crypto_alt avg `-3.7401` n `240`; crypto_major avg `-2.6392` n `8`; equity avg `-0.2637` n `187`; fx avg `-0.1093` n `6`; index avg `-0.0412` n `27`; metal avg `-0.1939` n `21`; unknown avg `-0.9299` n `858`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1253`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0895`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0711`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.067`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0582`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0571`, n `668`, weak_sample_signal
