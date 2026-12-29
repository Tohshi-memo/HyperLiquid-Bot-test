# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T08:37:39.354036+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0134` n `13`; crypto_alt avg `0.1505` n `240`; crypto_major avg `0.1118` n `8`; equity avg `0.0268` n `206`; fx avg `-0.0021` n `6`; index avg `0.0054` n `27`; metal avg `0.0752` n `21`; unknown avg `0.2191` n `1406`
- 1h: commodity avg `0.064` n `13`; crypto_alt avg `-0.1424` n `240`; crypto_major avg `-0.3059` n `8`; equity avg `-0.0024` n `206`; fx avg `0.0048` n `6`; index avg `0.0046` n `27`; metal avg `0.1758` n `21`; unknown avg `1.3469` n `1342`
- 4h: commodity avg `-0.0` n `13`; crypto_alt avg `-0.4948` n `240`; crypto_major avg `-0.8817` n `8`; equity avg `0.1629` n `206`; fx avg `-0.0199` n `6`; index avg `0.046` n `27`; metal avg `0.2671` n `21`; unknown avg `2.0845` n `1308`
- 24h: commodity avg `-0.239` n `13`; crypto_alt avg `1.7237` n `240`; crypto_major avg `0.9843` n `8`; equity avg `1.9257` n `206`; fx avg `-0.1229` n `6`; index avg `0.1917` n `27`; metal avg `0.5836` n `21`; unknown avg `5.1323` n `1028`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1357`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1349`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1273`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1253`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.089`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
