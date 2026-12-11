# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T20:37:31.190077+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0213` n `13`; crypto_alt avg `0.1997` n `240`; crypto_major avg `0.2387` n `8`; equity avg `0.1925` n `169`; fx avg `0.0068` n `6`; index avg `0.022` n `27`; metal avg `0.0101` n `21`; unknown avg `28.5849` n `1277`
- 1h: commodity avg `-0.017` n `13`; crypto_alt avg `-0.0816` n `240`; crypto_major avg `0.0633` n `8`; equity avg `-0.0948` n `169`; fx avg `0.0195` n `6`; index avg `-0.0184` n `27`; metal avg `0.0112` n `21`; unknown avg `29.8446` n `1245`
- 4h: commodity avg `-0.1688` n `13`; crypto_alt avg `0.2248` n `240`; crypto_major avg `0.2329` n `8`; equity avg `-0.7974` n `169`; fx avg `0.0014` n `6`; index avg `-0.0567` n `27`; metal avg `0.0586` n `21`; unknown avg `21.6151` n `1245`
- 24h: commodity avg `-1.4464` n `13`; crypto_alt avg `-0.6084` n `240`; crypto_major avg `-2.0809` n `8`; equity avg `-0.2279` n `169`; fx avg `-0.0191` n `6`; index avg `0.0222` n `27`; metal avg `0.0677` n `21`; unknown avg `18.1233` n `1000`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1811`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1238`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1071`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1068`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0839`, n `668`, weak_sample_signal
