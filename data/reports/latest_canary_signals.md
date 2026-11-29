# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T05:52:23.814366+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `75.92` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0067` n `13`; crypto_alt avg `0.1212` n `239`; crypto_major avg `0.4221` n `8`; equity avg `0.1075` n `168`; fx avg `0.0` n `6`; index avg `0.0095` n `27`; metal avg `0.0144` n `20`; unknown avg `3.5796` n `1264`
- 1h: commodity avg `0.0041` n `13`; crypto_alt avg `0.0104` n `239`; crypto_major avg `0.4886` n `8`; equity avg `0.122` n `168`; fx avg `-0.0008` n `6`; index avg `0.0133` n `27`; metal avg `0.0086` n `20`; unknown avg `0.5412` n `1258`
- 4h: commodity avg `-0.0045` n `13`; crypto_alt avg `-0.127` n `239`; crypto_major avg `0.439` n `8`; equity avg `0.4836` n `168`; fx avg `0.0031` n `6`; index avg `0.0551` n `27`; metal avg `0.0372` n `20`; unknown avg `0.3371` n `1246`
- 24h: commodity avg `0.1015` n `13`; crypto_alt avg `-1.6119` n `239`; crypto_major avg `-0.3157` n `8`; equity avg `0.6285` n `168`; fx avg `0.0021` n `6`; index avg `0.0571` n `27`; metal avg `0.0792` n `20`; unknown avg `0.9719` n `1055`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1671`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1493`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1382`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1341`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0965`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0713`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.059`, n `668`, weak_sample_signal
