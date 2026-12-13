# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T00:52:31.776319+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0056` n `13`; crypto_alt avg `0.1952` n `240`; crypto_major avg `0.0017` n `8`; equity avg `0.0302` n `169`; fx avg `-0.0005` n `6`; index avg `0.0036` n `27`; metal avg `0.0046` n `21`; unknown avg `0.1012` n `1276`
- 1h: commodity avg `0.0029` n `13`; crypto_alt avg `0.7611` n `240`; crypto_major avg `0.4116` n `8`; equity avg `0.0791` n `169`; fx avg `-0.0022` n `6`; index avg `0.0089` n `27`; metal avg `-0.0045` n `21`; unknown avg `1.8522` n `1252`
- 4h: commodity avg `0.0072` n `13`; crypto_alt avg `0.4494` n `240`; crypto_major avg `0.0637` n `8`; equity avg `-0.0489` n `169`; fx avg `0.0066` n `6`; index avg `-0.0061` n `27`; metal avg `-0.0182` n `21`; unknown avg `15.3669` n `1224`
- 24h: commodity avg `-0.0223` n `13`; crypto_alt avg `0.2738` n `240`; crypto_major avg `0.5715` n `8`; equity avg `0.272` n `169`; fx avg `0.0164` n `6`; index avg `-0.0127` n `27`; metal avg `-0.0294` n `21`; unknown avg `109.6644` n `1101`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1597`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1317`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1103`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
