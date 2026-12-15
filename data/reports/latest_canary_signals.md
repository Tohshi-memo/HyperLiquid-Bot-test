# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T10:22:28.981629+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0651` n `13`; crypto_alt avg `0.0243` n `240`; crypto_major avg `0.2211` n `8`; equity avg `-0.0878` n `169`; fx avg `0.0208` n `6`; index avg `-0.0196` n `27`; metal avg `-0.0224` n `21`; unknown avg `0.1288` n `1278`
- 1h: commodity avg `-0.1228` n `13`; crypto_alt avg `0.1109` n `240`; crypto_major avg `0.5052` n `8`; equity avg `-0.1911` n `169`; fx avg `0.0397` n `6`; index avg `-0.037` n `27`; metal avg `0.0634` n `21`; unknown avg `0.2116` n `1266`
- 4h: commodity avg `-0.385` n `13`; crypto_alt avg `0.9014` n `240`; crypto_major avg `0.7547` n `8`; equity avg `-0.2491` n `169`; fx avg `0.0031` n `6`; index avg `-0.0358` n `27`; metal avg `0.0913` n `21`; unknown avg `0.6159` n `1190`
- 24h: commodity avg `-0.7205` n `13`; crypto_alt avg `-3.4755` n `240`; crypto_major avg `-3.3217` n `8`; equity avg `-1.1726` n `169`; fx avg `0.0763` n `6`; index avg `-0.1688` n `27`; metal avg `0.1721` n `21`; unknown avg `0.121` n `1119`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1557`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1395`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1211`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1047`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1005`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
