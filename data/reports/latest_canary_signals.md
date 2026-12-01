# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T01:37:31.909973+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0238` n `13`; crypto_alt avg `-0.0222` n `239`; crypto_major avg `-0.0619` n `8`; equity avg `-0.2344` n `168`; fx avg `0.0049` n `6`; index avg `-0.0206` n `27`; metal avg `0.0041` n `21`; unknown avg `-0.0638` n `1267`
- 1h: commodity avg `-0.0509` n `13`; crypto_alt avg `0.0722` n `239`; crypto_major avg `-0.0752` n `8`; equity avg `0.0201` n `168`; fx avg `0.0074` n `6`; index avg `0.0462` n `27`; metal avg `-0.0401` n `21`; unknown avg `17.9301` n `1253`
- 4h: commodity avg `-0.0448` n `13`; crypto_alt avg `1.0975` n `239`; crypto_major avg `1.2761` n `8`; equity avg `0.1967` n `168`; fx avg `0.0231` n `6`; index avg `0.0638` n `27`; metal avg `-0.1146` n `21`; unknown avg `21.8347` n `1211`
- 24h: commodity avg `-0.313` n `13`; crypto_alt avg `1.4487` n `239`; crypto_major avg `1.2713` n `8`; equity avg `2.6218` n `168`; fx avg `-0.3061` n `6`; index avg `0.2795` n `27`; metal avg `-0.6306` n `21`; unknown avg `104.0859` n `1061`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0748`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0566`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0541`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0514`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0442`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0418`, n `668`, weak_sample_signal
