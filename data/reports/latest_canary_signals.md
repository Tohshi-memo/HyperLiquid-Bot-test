# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T03:37:39.603314+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0237` n `13`; crypto_alt avg `0.0776` n `240`; crypto_major avg `0.1139` n `8`; equity avg `-0.1312` n `170`; fx avg `-0.0162` n `6`; index avg `-0.0092` n `27`; metal avg `-0.0193` n `21`; unknown avg `-0.0496` n `1273`
- 1h: commodity avg `0.02` n `13`; crypto_alt avg `0.1422` n `240`; crypto_major avg `0.1811` n `8`; equity avg `0.0988` n `170`; fx avg `0.0118` n `6`; index avg `0.0252` n `27`; metal avg `0.0036` n `21`; unknown avg `0.8028` n `1255`
- 4h: commodity avg `0.0181` n `13`; crypto_alt avg `0.2341` n `240`; crypto_major avg `-0.3573` n `8`; equity avg `-0.0632` n `170`; fx avg `0.0048` n `6`; index avg `-0.0263` n `27`; metal avg `-0.1712` n `21`; unknown avg `4.1068` n `1239`
- 24h: commodity avg `-0.0934` n `13`; crypto_alt avg `2.1112` n `240`; crypto_major avg `0.1014` n `8`; equity avg `2.0846` n `170`; fx avg `-0.0691` n `6`; index avg `0.2554` n `27`; metal avg `0.1547` n `21`; unknown avg `285.8017` n `1094`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1584`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1564`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1435`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1379`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1335`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1164`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0979`, n `668`, weak_sample_signal
