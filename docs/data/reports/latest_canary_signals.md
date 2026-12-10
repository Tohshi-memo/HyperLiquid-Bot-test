# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T13:37:34.695977+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0105` n `13`; crypto_alt avg `0.1197` n `240`; crypto_major avg `-0.3501` n `8`; equity avg `-0.2163` n `169`; fx avg `-0.0137` n `6`; index avg `-0.0406` n `27`; metal avg `-0.1099` n `21`; unknown avg `0.4065` n `1272`
- 1h: commodity avg `0.0329` n `13`; crypto_alt avg `0.1518` n `240`; crypto_major avg `-0.1073` n `8`; equity avg `0.1032` n `169`; fx avg `-0.0327` n `6`; index avg `-0.0131` n `27`; metal avg `0.0466` n `21`; unknown avg `0.2967` n `1260`
- 4h: commodity avg `0.3803` n `13`; crypto_alt avg `0.492` n `240`; crypto_major avg `0.8073` n `8`; equity avg `0.6939` n `169`; fx avg `-0.0332` n `6`; index avg `0.0433` n `27`; metal avg `0.2753` n `21`; unknown avg `0.5999` n `1246`
- 24h: commodity avg `0.0924` n `13`; crypto_alt avg `0.0533` n `240`; crypto_major avg `-1.9579` n `8`; equity avg `1.4661` n `169`; fx avg `-0.0757` n `6`; index avg `0.0462` n `27`; metal avg `-0.0651` n `21`; unknown avg `79.6662` n `1070`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1417`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0974`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0538`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0496`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0476`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0472`, n `668`, weak_sample_signal
