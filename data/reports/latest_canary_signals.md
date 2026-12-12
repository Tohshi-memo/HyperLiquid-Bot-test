# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T23:37:23.994965+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0031` n `13`; crypto_alt avg `0.1657` n `240`; crypto_major avg `0.0961` n `8`; equity avg `0.0372` n `169`; fx avg `0.0015` n `6`; index avg `-0.006` n `27`; metal avg `-0.0036` n `21`; unknown avg `0.2433` n `1278`
- 1h: commodity avg `0.0045` n `13`; crypto_alt avg `-0.3876` n `240`; crypto_major avg `-0.7885` n `8`; equity avg `-0.1976` n `169`; fx avg `0.0049` n `6`; index avg `-0.0302` n `27`; metal avg `-0.0263` n `21`; unknown avg `1.823` n `1256`
- 4h: commodity avg `-0.0142` n `13`; crypto_alt avg `-0.3109` n `240`; crypto_major avg `-0.3832` n `8`; equity avg `-0.1315` n `169`; fx avg `0.0088` n `6`; index avg `-0.0194` n `27`; metal avg `-0.0161` n `21`; unknown avg `4.0949` n `1172`
- 24h: commodity avg `-0.027` n `13`; crypto_alt avg `-0.8152` n `240`; crypto_major avg `0.3146` n `8`; equity avg `0.1579` n `169`; fx avg `0.0424` n `6`; index avg `-0.0297` n `27`; metal avg `0.0241` n `21`; unknown avg `108.6342` n `1101`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1599`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1113`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1018`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1003`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
