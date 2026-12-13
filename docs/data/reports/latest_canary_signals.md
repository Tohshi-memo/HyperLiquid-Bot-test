# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T05:07:37.595322+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0144` n `13`; crypto_alt avg `0.4415` n `240`; crypto_major avg `0.5197` n `8`; equity avg `0.285` n `169`; fx avg `0.0051` n `6`; index avg `0.0273` n `27`; metal avg `0.0245` n `21`; unknown avg `4.3418` n `1260`
- 1h: commodity avg `0.0376` n `13`; crypto_alt avg `0.7393` n `240`; crypto_major avg `0.8927` n `8`; equity avg `0.3338` n `169`; fx avg `0.0041` n `6`; index avg `0.0385` n `27`; metal avg `0.0351` n `21`; unknown avg `0.655` n `1252`
- 4h: commodity avg `0.0482` n `13`; crypto_alt avg `0.3771` n `240`; crypto_major avg `1.4044` n `8`; equity avg `0.4867` n `169`; fx avg `0.0024` n `6`; index avg `0.0516` n `27`; metal avg `0.0505` n `21`; unknown avg `0.7229` n `1240`
- 24h: commodity avg `0.1203` n `13`; crypto_alt avg `0.2283` n `240`; crypto_major avg `1.2849` n `8`; equity avg `0.6045` n `169`; fx avg `0.0133` n `6`; index avg `0.041` n `27`; metal avg `0.0434` n `21`; unknown avg `110.8676` n `1093`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1552`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1314`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1074`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
