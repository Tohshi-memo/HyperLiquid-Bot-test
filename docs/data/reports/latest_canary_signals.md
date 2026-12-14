# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T22:22:29.096771+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0076` n `13`; crypto_alt avg `-0.0148` n `240`; crypto_major avg `-0.1149` n `8`; equity avg `0.0161` n `169`; fx avg `0.0121` n `6`; index avg `0.0057` n `27`; metal avg `0.0021` n `21`; unknown avg `244.7134` n `1277`
- 1h: commodity avg `-0.074` n `13`; crypto_alt avg `-0.3293` n `240`; crypto_major avg `0.0104` n `8`; equity avg `0.0493` n `169`; fx avg `0.0059` n `6`; index avg `0.0212` n `27`; metal avg `0.0286` n `21`; unknown avg `0.0772` n `1245`
- 4h: commodity avg `-0.1749` n `13`; crypto_alt avg `-1.1438` n `240`; crypto_major avg `-0.6991` n `8`; equity avg `-0.4167` n `169`; fx avg `0.0172` n `6`; index avg `-0.0331` n `27`; metal avg `-0.0357` n `21`; unknown avg `0.2282` n `1197`
- 24h: commodity avg `-0.1806` n `13`; crypto_alt avg `-2.0768` n `240`; crypto_major avg `-1.859` n `8`; equity avg `-1.813` n `169`; fx avg `-0.1318` n `6`; index avg `-0.1592` n `27`; metal avg `-0.8768` n `21`; unknown avg `0.1312` n `985`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1729`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1414`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1244`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1197`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1114`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1079`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0978`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0967`, n `668`, weak_sample_signal
