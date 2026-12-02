# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T06:22:28.556094+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0248` n `13`; crypto_alt avg `-0.2072` n `240`; crypto_major avg `-0.0693` n `8`; equity avg `0.0223` n `168`; fx avg `-0.0065` n `6`; index avg `0.0049` n `27`; metal avg `0.0222` n `21`; unknown avg `60.3193` n `1264`
- 1h: commodity avg `0.0494` n `13`; crypto_alt avg `-0.2736` n `240`; crypto_major avg `-0.1643` n `8`; equity avg `-0.1423` n `168`; fx avg `0.0213` n `6`; index avg `-0.0153` n `27`; metal avg `-0.0834` n `21`; unknown avg `163.6522` n `1240`
- 4h: commodity avg `0.0856` n `13`; crypto_alt avg `-0.004` n `240`; crypto_major avg `0.2472` n `8`; equity avg `-0.9607` n `168`; fx avg `-0.0028` n `6`; index avg `-0.1409` n `27`; metal avg `0.2979` n `21`; unknown avg `3.242` n `1228`
- 24h: commodity avg `0.9687` n `13`; crypto_alt avg `-1.0698` n `240`; crypto_major avg `-0.6884` n `8`; equity avg `0.7443` n `168`; fx avg `0.0181` n `6`; index avg `0.0711` n `27`; metal avg `-0.0286` n `21`; unknown avg `1.1219` n `1106`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0525`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0515`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0474`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0473`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0445`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0416`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0392`, n `668`, weak_sample_signal
