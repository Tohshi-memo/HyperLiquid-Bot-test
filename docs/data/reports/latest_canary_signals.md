# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T07:37:25.443521+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0209` n `13`; crypto_alt avg `-0.0564` n `240`; crypto_major avg `-0.2946` n `8`; equity avg `-0.0168` n `169`; fx avg `0.018` n `6`; index avg `-0.0027` n `27`; metal avg `0.0736` n `21`; unknown avg `2.5274` n `1222`
- 1h: commodity avg `-0.1189` n `13`; crypto_alt avg `-0.3445` n `240`; crypto_major avg `-0.3902` n `8`; equity avg `-0.0573` n `169`; fx avg `0.0257` n `6`; index avg `-0.0233` n `27`; metal avg `0.1631` n `21`; unknown avg `2.0539` n `1182`
- 4h: commodity avg `-0.3514` n `13`; crypto_alt avg `-0.2636` n `240`; crypto_major avg `-0.5111` n `8`; equity avg `-0.2581` n `169`; fx avg `-0.0118` n `6`; index avg `-0.1121` n `27`; metal avg `0.2416` n `21`; unknown avg `0.9948` n `1144`
- 24h: commodity avg `-0.2763` n `13`; crypto_alt avg `-3.3718` n `240`; crypto_major avg `-3.6889` n `8`; equity avg `-4.2303` n `169`; fx avg `-0.1279` n `6`; index avg `-0.6138` n `27`; metal avg `-0.9712` n `21`; unknown avg `78.658` n `1054`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1739`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1617`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1371`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1358`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1232`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1227`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0964`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
