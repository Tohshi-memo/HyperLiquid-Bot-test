# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T02:07:26.627216+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0401` n `13`; crypto_alt avg `0.4697` n `240`; crypto_major avg `0.2068` n `8`; equity avg `0.1883` n `169`; fx avg `-0.0061` n `6`; index avg `0.0512` n `27`; metal avg `-0.0479` n `21`; unknown avg `0.0768` n `1258`
- 1h: commodity avg `0.1869` n `13`; crypto_alt avg `0.8251` n `240`; crypto_major avg `0.5469` n `8`; equity avg `0.186` n `169`; fx avg `0.0246` n `6`; index avg `0.068` n `27`; metal avg `-0.1427` n `21`; unknown avg `0.3573` n `1258`
- 4h: commodity avg `0.2039` n `13`; crypto_alt avg `0.2115` n `240`; crypto_major avg `-0.8845` n `8`; equity avg `-0.6415` n `169`; fx avg `0.1463` n `6`; index avg `-0.0374` n `27`; metal avg `-0.2658` n `21`; unknown avg `3.2628` n `1236`
- 24h: commodity avg `0.0818` n `13`; crypto_alt avg `0.7944` n `240`; crypto_major avg `-0.7334` n `8`; equity avg `-1.1162` n `169`; fx avg `0.3123` n `6`; index avg `-0.1824` n `27`; metal avg `0.073` n `21`; unknown avg `44.9781` n `1125`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1682`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1603`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1493`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1491`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.145`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1261`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1254`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1107`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
