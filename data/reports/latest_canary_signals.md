# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T18:22:38.318430+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0097` n `13`; crypto_alt avg `0.0359` n `240`; crypto_major avg `0.1116` n `8`; equity avg `0.0812` n `188`; fx avg `0.0055` n `6`; index avg `0.0051` n `27`; metal avg `0.0099` n `21`; unknown avg `-0.0583` n `1290`
- 1h: commodity avg `0.0689` n `13`; crypto_alt avg `0.0142` n `240`; crypto_major avg `-0.1626` n `8`; equity avg `0.2539` n `188`; fx avg `-0.0008` n `6`; index avg `0.0441` n `27`; metal avg `-0.0213` n `21`; unknown avg `0.7912` n `1270`
- 4h: commodity avg `-0.06` n `13`; crypto_alt avg `-0.6235` n `240`; crypto_major avg `-0.5194` n `8`; equity avg `-0.656` n `187`; fx avg `-0.0514` n `6`; index avg `-0.0637` n `27`; metal avg `-0.017` n `21`; unknown avg `-0.5209` n `1254`
- 24h: commodity avg `0.1459` n `13`; crypto_alt avg `-3.5525` n `240`; crypto_major avg `-3.1086` n `8`; equity avg `0.1335` n `187`; fx avg `-0.1257` n `6`; index avg `-0.0095` n `27`; metal avg `-0.2359` n `21`; unknown avg `-1.334` n `862`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1301`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0684`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0683`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
