# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T08:22:28.945551+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.043` n `13`; crypto_alt avg `-0.2664` n `240`; crypto_major avg `-0.4123` n `8`; equity avg `-0.1993` n `169`; fx avg `-0.0192` n `6`; index avg `-0.0241` n `27`; metal avg `-0.0222` n `21`; unknown avg `0.4439` n `1230`
- 1h: commodity avg `-0.052` n `13`; crypto_alt avg `-0.0627` n `240`; crypto_major avg `-0.4145` n `8`; equity avg `-0.3242` n `169`; fx avg `-0.0391` n `6`; index avg `-0.0448` n `27`; metal avg `-0.1247` n `21`; unknown avg `1.0625` n `1214`
- 4h: commodity avg `-0.1785` n `13`; crypto_alt avg `0.2841` n `240`; crypto_major avg `-0.7038` n `8`; equity avg `-0.4703` n `169`; fx avg `-0.0538` n `6`; index avg `-0.0593` n `27`; metal avg `-0.2305` n `21`; unknown avg `332.4156` n `1124`
- 24h: commodity avg `-0.5532` n `13`; crypto_alt avg `1.6911` n `240`; crypto_major avg `1.1212` n `8`; equity avg `2.0773` n `169`; fx avg `-0.0414` n `6`; index avg `0.1113` n `27`; metal avg `-0.1029` n `21`; unknown avg `281.3517` n `1022`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1372`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1164`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0622`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0604`, n `668`, weak_sample_signal
