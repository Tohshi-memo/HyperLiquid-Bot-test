# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T20:22:34.314595+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0441` n `13`; crypto_alt avg `-0.2083` n `240`; crypto_major avg `-0.3462` n `8`; equity avg `0.0162` n `169`; fx avg `0.0005` n `6`; index avg `-0.0168` n `27`; metal avg `-0.0038` n `21`; unknown avg `0.4167` n `1260`
- 1h: commodity avg `-0.1563` n `13`; crypto_alt avg `-0.0031` n `240`; crypto_major avg `-0.1852` n `8`; equity avg `-0.2998` n `169`; fx avg `-0.0044` n `6`; index avg `-0.024` n `27`; metal avg `0.0802` n `21`; unknown avg `163.5649` n `1230`
- 4h: commodity avg `-0.4218` n `13`; crypto_alt avg `-0.2592` n `240`; crypto_major avg `-0.7827` n `8`; equity avg `-0.178` n `169`; fx avg `0.006` n `6`; index avg `-0.0104` n `27`; metal avg `0.1028` n `21`; unknown avg `46.2041` n `1230`
- 24h: commodity avg `-0.8332` n `13`; crypto_alt avg `0.2961` n `240`; crypto_major avg `-1.3061` n `8`; equity avg `-4.103` n `169`; fx avg `-0.0767` n `6`; index avg `-0.3459` n `27`; metal avg `-0.364` n `21`; unknown avg `159.9463` n `1017`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1581`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1208`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1117`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1095`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1013`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1012`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
