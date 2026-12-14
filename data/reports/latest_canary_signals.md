# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T07:22:24.607954+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0595` n `13`; crypto_alt avg `-0.2069` n `240`; crypto_major avg `-0.1565` n `8`; equity avg `-0.0291` n `169`; fx avg `-0.0016` n `6`; index avg `-0.0013` n `27`; metal avg `-0.0419` n `21`; unknown avg `0.2198` n `1275`
- 1h: commodity avg `-0.2017` n `13`; crypto_alt avg `-0.2856` n `240`; crypto_major avg `-0.2907` n `8`; equity avg `0.3029` n `169`; fx avg `0.0125` n `6`; index avg `0.0343` n `27`; metal avg `0.019` n `21`; unknown avg `0.0737` n `1261`
- 4h: commodity avg `-0.0246` n `13`; crypto_alt avg `0.2122` n `240`; crypto_major avg `0.2726` n `8`; equity avg `0.2222` n `169`; fx avg `0.0347` n `6`; index avg `0.0085` n `27`; metal avg `-0.0572` n `21`; unknown avg `0.1917` n `1205`
- 24h: commodity avg `0.1457` n `13`; crypto_alt avg `-0.4033` n `240`; crypto_major avg `-0.9923` n `8`; equity avg `-0.6469` n `169`; fx avg `-0.0231` n `6`; index avg `-0.0276` n `27`; metal avg `-0.3059` n `21`; unknown avg `837.5662` n `1022`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.157`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1295`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1067`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1062`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
