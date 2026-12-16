# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T05:52:28.248184+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0161` n `13`; crypto_alt avg `-0.2972` n `240`; crypto_major avg `-0.5094` n `8`; equity avg `-0.2751` n `169`; fx avg `0.0149` n `6`; index avg `-0.0465` n `27`; metal avg `-0.1424` n `21`; unknown avg `7.6154` n `1278`
- 1h: commodity avg `-0.0587` n `13`; crypto_alt avg `-0.2024` n `240`; crypto_major avg `-0.2624` n `8`; equity avg `-0.0733` n `169`; fx avg `0.0102` n `6`; index avg `-0.0449` n `27`; metal avg `-0.1083` n `21`; unknown avg `9.3239` n `1264`
- 4h: commodity avg `-0.055` n `13`; crypto_alt avg `0.7444` n `240`; crypto_major avg `0.773` n `8`; equity avg `2.1702` n `169`; fx avg `-0.0852` n `6`; index avg `0.1948` n `27`; metal avg `0.0316` n `21`; unknown avg `1.236` n `1246`
- 24h: commodity avg `-0.2613` n `13`; crypto_alt avg `1.4203` n `240`; crypto_major avg `1.2308` n `8`; equity avg `0.3742` n `169`; fx avg `0.1195` n `6`; index avg `-0.0845` n `27`; metal avg `-0.2252` n `21`; unknown avg `45.4106` n `1124`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1679`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.164`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1574`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1521`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1452`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1279`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1216`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1215`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1138`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0996`, n `668`, weak_sample_signal
