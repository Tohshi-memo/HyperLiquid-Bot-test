# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T09:22:37.211608+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0139` n `13`; crypto_alt avg `0.1752` n `240`; crypto_major avg `-0.0845` n `8`; equity avg `-0.1904` n `169`; fx avg `-0.0121` n `6`; index avg `-0.0221` n `27`; metal avg `-0.0479` n `21`; unknown avg `3.8012` n `1278`
- 1h: commodity avg `-0.1639` n `13`; crypto_alt avg `1.3229` n `240`; crypto_major avg `1.1826` n `8`; equity avg `0.026` n `169`; fx avg `-0.0105` n `6`; index avg `-0.0029` n `27`; metal avg `-0.0334` n `21`; unknown avg `5.0053` n `1224`
- 4h: commodity avg `-0.2504` n `13`; crypto_alt avg `0.2379` n `240`; crypto_major avg `-0.2038` n `8`; equity avg `0.1045` n `169`; fx avg `-0.0187` n `6`; index avg `0.0171` n `27`; metal avg `-0.0071` n `21`; unknown avg `5.5988` n `1171`
- 24h: commodity avg `-0.4896` n `13`; crypto_alt avg `-3.6348` n `240`; crypto_major avg `-4.0074` n `8`; equity avg `-1.608` n `169`; fx avg `0.0497` n `6`; index avg `-0.2027` n `27`; metal avg `-0.0379` n `21`; unknown avg `3.9239` n `1117`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1556`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1377`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1243`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1118`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1101`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1087`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1026`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0989`, n `668`, weak_sample_signal
