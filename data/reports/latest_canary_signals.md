# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T14:22:28.058712+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1227` n `13`; crypto_alt avg `-0.2348` n `240`; crypto_major avg `-0.1148` n `8`; equity avg `-0.027` n `169`; fx avg `0.0059` n `6`; index avg `0.0013` n `27`; metal avg `-0.053` n `21`; unknown avg `0.2954` n `1279`
- 1h: commodity avg `-0.0564` n `13`; crypto_alt avg `-0.044` n `240`; crypto_major avg `0.2386` n `8`; equity avg `0.1312` n `169`; fx avg `0.0049` n `6`; index avg `0.0274` n `27`; metal avg `0.0121` n `21`; unknown avg `0.0346` n `1261`
- 4h: commodity avg `-0.3519` n `13`; crypto_alt avg `-0.0953` n `240`; crypto_major avg `0.368` n `8`; equity avg `0.0594` n `169`; fx avg `-0.0473` n `6`; index avg `0.0426` n `27`; metal avg `0.2577` n `21`; unknown avg `-0.0793` n `1249`
- 24h: commodity avg `-0.0701` n `13`; crypto_alt avg `-0.561` n `240`; crypto_major avg `-0.5772` n `8`; equity avg `-1.0341` n `169`; fx avg `-0.0309` n `6`; index avg `-0.0532` n `27`; metal avg `-0.4218` n `21`; unknown avg `1.7432` n `1017`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1581`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1192`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1099`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1055`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
