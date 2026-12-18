# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T06:52:28.440473+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0166` n `13`; crypto_alt avg `0.0833` n `240`; crypto_major avg `0.2063` n `8`; equity avg `0.0258` n `170`; fx avg `0.0392` n `6`; index avg `0.0043` n `27`; metal avg `0.0423` n `21`; unknown avg `0.2063` n `1281`
- 1h: commodity avg `0.0004` n `13`; crypto_alt avg `0.0709` n `240`; crypto_major avg `0.23` n `8`; equity avg `0.0814` n `170`; fx avg `0.0209` n `6`; index avg `-0.0006` n `27`; metal avg `0.0588` n `21`; unknown avg `-0.0741` n `1243`
- 4h: commodity avg `-0.0258` n `13`; crypto_alt avg `0.0854` n `240`; crypto_major avg `0.56` n `8`; equity avg `-0.2492` n `170`; fx avg `0.0148` n `6`; index avg `-0.0185` n `27`; metal avg `-0.0478` n `21`; unknown avg `0.7502` n `1225`
- 24h: commodity avg `0.0121` n `13`; crypto_alt avg `1.4828` n `240`; crypto_major avg `-0.1054` n `8`; equity avg `1.105` n `170`; fx avg `0.0035` n `6`; index avg `0.175` n `27`; metal avg `-0.0244` n `21`; unknown avg `514.6352` n `1094`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1339`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1316`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1293`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1181`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1176`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1054`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1018`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.093`, n `668`, weak_sample_signal
