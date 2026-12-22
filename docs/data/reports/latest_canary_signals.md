# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T02:16:44.797038+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0003` n `13`; crypto_alt avg `0.0215` n `240`; crypto_major avg `0.0246` n `8`; equity avg `-0.1323` n `188`; fx avg `-0.0107` n `6`; index avg `-0.0136` n `27`; metal avg `-0.0144` n `21`; unknown avg `-0.1533` n `1292`
- 1h: commodity avg `-0.0683` n `13`; crypto_alt avg `0.1526` n `240`; crypto_major avg `0.1604` n `8`; equity avg `0.0487` n `188`; fx avg `0.0277` n `6`; index avg `0.0106` n `27`; metal avg `0.133` n `21`; unknown avg `0.1425` n `1274`
- 4h: commodity avg `-0.0839` n `13`; crypto_alt avg `-0.2964` n `240`; crypto_major avg `-0.1638` n `8`; equity avg `-0.0123` n `188`; fx avg `0.0306` n `6`; index avg `-0.0255` n `27`; metal avg `0.0268` n `21`; unknown avg `3.7177` n `1246`
- 24h: commodity avg `0.122` n `13`; crypto_alt avg `-2.6334` n `240`; crypto_major avg `-2.3738` n `8`; equity avg `-0.1653` n `187`; fx avg `-0.0133` n `6`; index avg `0.0003` n `27`; metal avg `-0.3289` n `21`; unknown avg `0.5894` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1223`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0893`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.088`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0773`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0649`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.064`, n `668`, weak_sample_signal
