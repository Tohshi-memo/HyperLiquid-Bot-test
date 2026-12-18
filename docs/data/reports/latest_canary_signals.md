# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T03:52:30.586844+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0147` n `13`; crypto_alt avg `0.1181` n `240`; crypto_major avg `0.2463` n `8`; equity avg `0.1054` n `170`; fx avg `-0.0021` n `6`; index avg `0.0152` n `27`; metal avg `0.0158` n `21`; unknown avg `0.8727` n `1277`
- 1h: commodity avg `-0.0065` n `13`; crypto_alt avg `0.2365` n `240`; crypto_major avg `0.4705` n `8`; equity avg `0.1298` n `170`; fx avg `0.0017` n `6`; index avg `0.0247` n `27`; metal avg `-0.0495` n `21`; unknown avg `0.8623` n `1259`
- 4h: commodity avg `0.0459` n `13`; crypto_alt avg `0.4551` n `240`; crypto_major avg `0.0374` n `8`; equity avg `-0.0626` n `170`; fx avg `0.0025` n `6`; index avg `-0.0061` n `27`; metal avg `-0.1492` n `21`; unknown avg `5.5965` n `1243`
- 24h: commodity avg `-0.1179` n `13`; crypto_alt avg `2.1596` n `240`; crypto_major avg `0.2078` n `8`; equity avg `2.0985` n `170`; fx avg `-0.0744` n `6`; index avg `0.2919` n `27`; metal avg `0.1466` n `21`; unknown avg `285.8503` n `1094`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1554`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1436`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1379`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1329`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0989`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
