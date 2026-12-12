# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T21:22:26.687471+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0099` n `13`; crypto_alt avg `-0.1213` n `240`; crypto_major avg `-0.0552` n `8`; equity avg `-0.0302` n `169`; fx avg `0.0005` n `6`; index avg `-0.0037` n `27`; metal avg `-0.0032` n `21`; unknown avg `3.1062` n `1276`
- 1h: commodity avg `-0.0001` n `13`; crypto_alt avg `-0.1294` n `240`; crypto_major avg `-0.0128` n `8`; equity avg `-0.0453` n `169`; fx avg `0.0054` n `6`; index avg `-0.0037` n `27`; metal avg `-0.0001` n `21`; unknown avg `6.4589` n `1202`
- 4h: commodity avg `-0.0554` n `13`; crypto_alt avg `-0.1846` n `240`; crypto_major avg `-0.1535` n `8`; equity avg `-0.0531` n `169`; fx avg `0.0111` n `6`; index avg `-0.0089` n `27`; metal avg `0.0067` n `21`; unknown avg `4.5624` n `1184`
- 24h: commodity avg `-0.0771` n `13`; crypto_alt avg `-0.1561` n `240`; crypto_major avg `1.188` n `8`; equity avg `0.4173` n `169`; fx avg `-0.0111` n `6`; index avg `-0.0074` n `27`; metal avg `0.0588` n `21`; unknown avg `1.6249` n `1081`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1601`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1208`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1003`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
