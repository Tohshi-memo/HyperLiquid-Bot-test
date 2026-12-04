# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T01:37:34.946377+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0277` n `13`; crypto_alt avg `-0.2893` n `240`; crypto_major avg `-0.2299` n `8`; equity avg `0.0273` n `169`; fx avg `0.0054` n `6`; index avg `-0.0212` n `27`; metal avg `-0.0139` n `21`; unknown avg `0.0645` n `1251`
- 1h: commodity avg `0.0435` n `13`; crypto_alt avg `-0.6116` n `240`; crypto_major avg `-0.4923` n `8`; equity avg `0.1513` n `169`; fx avg `0.0063` n `6`; index avg `-0.0157` n `27`; metal avg `0.0826` n `21`; unknown avg `-0.1769` n `1243`
- 4h: commodity avg `0.0143` n `13`; crypto_alt avg `-1.0046` n `240`; crypto_major avg `-0.4753` n `8`; equity avg `0.4452` n `169`; fx avg `-0.0459` n `6`; index avg `0.0043` n `27`; metal avg `0.0552` n `21`; unknown avg `19.2074` n `1223`
- 24h: commodity avg `-0.3683` n `13`; crypto_alt avg `-2.8362` n `240`; crypto_major avg `-4.1989` n `8`; equity avg `2.8856` n `169`; fx avg `-0.1456` n `6`; index avg `0.2157` n `27`; metal avg `0.5306` n `21`; unknown avg `209.7788` n `1008`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1115`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0698`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0591`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0545`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0508`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0452`, n `668`, weak_sample_signal
