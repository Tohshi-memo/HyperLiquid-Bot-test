# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T09:22:31.418742+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0078` n `13`; crypto_alt avg `-0.1427` n `240`; crypto_major avg `-0.0102` n `8`; equity avg `0.275` n `170`; fx avg `0.0125` n `6`; index avg `0.0467` n `27`; metal avg `-0.0188` n `21`; unknown avg `0.0227` n `1281`
- 1h: commodity avg `-0.1123` n `13`; crypto_alt avg `-0.6858` n `240`; crypto_major avg `-0.1904` n `8`; equity avg `0.2898` n `170`; fx avg `0.0538` n `6`; index avg `0.051` n `27`; metal avg `-0.1308` n `21`; unknown avg `-0.1759` n `1243`
- 4h: commodity avg `-0.2809` n `13`; crypto_alt avg `-0.2213` n `240`; crypto_major avg `0.173` n `8`; equity avg `0.7031` n `170`; fx avg `0.0745` n `6`; index avg `0.0804` n `27`; metal avg `-0.1646` n `21`; unknown avg `0.5848` n `1147`
- 24h: commodity avg `-0.34` n `13`; crypto_alt avg `0.8392` n `240`; crypto_major avg `-0.1525` n `8`; equity avg `1.3542` n `170`; fx avg `-0.0196` n `6`; index avg `0.223` n `27`; metal avg `-0.1927` n `21`; unknown avg `281.0499` n `1110`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1362`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.132`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1169`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
