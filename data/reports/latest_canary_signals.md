# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T05:52:35.236513+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0499` n `13`; crypto_alt avg `0.3616` n `240`; crypto_major avg `0.3992` n `8`; equity avg `0.1467` n `170`; fx avg `0.0015` n `6`; index avg `0.0174` n `27`; metal avg `0.069` n `21`; unknown avg `2.2214` n `1289`
- 1h: commodity avg `-0.1175` n `13`; crypto_alt avg `-0.0277` n `240`; crypto_major avg `0.0828` n `8`; equity avg `0.1302` n `170`; fx avg `0.0105` n `6`; index avg `0.0139` n `27`; metal avg `-0.1171` n `21`; unknown avg `0.1189` n `1265`
- 4h: commodity avg `-0.0231` n `13`; crypto_alt avg `0.3708` n `240`; crypto_major avg `-0.0209` n `8`; equity avg `1.3768` n `170`; fx avg `-0.0875` n `6`; index avg `0.1443` n `27`; metal avg `-0.1399` n `21`; unknown avg `0.2948` n `1243`
- 24h: commodity avg `-0.0089` n `13`; crypto_alt avg `-1.6466` n `240`; crypto_major avg `-0.7283` n `8`; equity avg `1.008` n `170`; fx avg `-0.1147` n `6`; index avg `0.0953` n `27`; metal avg `0.1398` n `21`; unknown avg `1.1734` n `976`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1137`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0691`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0567`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.055`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0549`, n `668`, weak_sample_signal
