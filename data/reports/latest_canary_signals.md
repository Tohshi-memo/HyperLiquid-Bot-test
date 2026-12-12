# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T10:07:28.826237+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.07` n `13`; crypto_alt avg `-0.0554` n `240`; crypto_major avg `0.1031` n `8`; equity avg `0.0331` n `169`; fx avg `-0.0019` n `6`; index avg `0.0011` n `27`; metal avg `0.017` n `21`; unknown avg `-0.002` n `1261`
- 1h: commodity avg `0.1049` n `13`; crypto_alt avg `-0.2726` n `240`; crypto_major avg `-0.1221` n `8`; equity avg `0.0597` n `169`; fx avg `-0.0027` n `6`; index avg `0.0087` n `27`; metal avg `0.0113` n `21`; unknown avg `18.8431` n `1265`
- 4h: commodity avg `0.0024` n `13`; crypto_alt avg `-0.3756` n `240`; crypto_major avg `0.1167` n `8`; equity avg `0.1241` n `169`; fx avg `-0.0035` n `6`; index avg `0.0141` n `27`; metal avg `-0.0186` n `21`; unknown avg `0.2769` n `1217`
- 24h: commodity avg `-0.8061` n `13`; crypto_alt avg `0.1643` n `240`; crypto_major avg `0.7058` n `8`; equity avg `1.1843` n `169`; fx avg `-0.1453` n `6`; index avg `0.226` n `27`; metal avg `0.0125` n `21`; unknown avg `5.8361` n `1111`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1692`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.102`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0941`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
