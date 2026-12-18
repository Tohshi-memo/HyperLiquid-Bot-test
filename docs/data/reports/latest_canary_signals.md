# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T07:22:31.374552+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0082` n `13`; crypto_alt avg `0.009` n `240`; crypto_major avg `0.0157` n `8`; equity avg `0.1781` n `170`; fx avg `-0.0005` n `6`; index avg `0.0387` n `27`; metal avg `-0.0113` n `21`; unknown avg `-0.1506` n `1281`
- 1h: commodity avg `-0.0169` n `13`; crypto_alt avg `-0.0774` n `240`; crypto_major avg `-0.0729` n `8`; equity avg `0.1337` n `170`; fx avg `0.0466` n `6`; index avg `0.034` n `27`; metal avg `-0.067` n `21`; unknown avg `152.1449` n `1261`
- 4h: commodity avg `-0.1238` n `13`; crypto_alt avg `0.1339` n `240`; crypto_major avg `0.5013` n `8`; equity avg `-0.1554` n `170`; fx avg `0.0033` n `6`; index avg `0.0112` n `27`; metal avg `-0.0591` n `21`; unknown avg `-0.5367` n `1223`
- 24h: commodity avg `-0.0739` n `13`; crypto_alt avg `1.5027` n `240`; crypto_major avg `-0.168` n `8`; equity avg `1.4434` n `170`; fx avg `-0.0005` n `6`; index avg `0.2442` n `27`; metal avg `-0.0915` n `21`; unknown avg `514.6754` n `1094`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1393`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1328`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1276`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1264`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1212`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.121`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
