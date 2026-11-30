# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T04:07:27.935442+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0186` n `13`; crypto_alt avg `0.0112` n `239`; crypto_major avg `-0.2071` n `8`; equity avg `0.0909` n `168`; fx avg `-0.0081` n `6`; index avg `0.02` n `27`; metal avg `0.0411` n `21`; unknown avg `0.2052` n `1245`
- 1h: commodity avg `0.0768` n `13`; crypto_alt avg `-0.0642` n `239`; crypto_major avg `0.1946` n `8`; equity avg `0.4666` n `168`; fx avg `-0.0265` n `6`; index avg `0.0586` n `27`; metal avg `0.0547` n `21`; unknown avg `-0.1322` n `1251`
- 4h: commodity avg `0.2887` n `13`; crypto_alt avg `0.2893` n `239`; crypto_major avg `0.7613` n `8`; equity avg `0.7048` n `168`; fx avg `-0.0958` n `6`; index avg `0.1185` n `27`; metal avg `-0.0476` n `21`; unknown avg `165.9539` n `1233`
- 24h: commodity avg `0.1081` n `13`; crypto_alt avg `0.9629` n `239`; crypto_major avg `2.379` n `8`; equity avg `1.9013` n `168`; fx avg `-0.0819` n `6`; index avg `0.2645` n `27`; metal avg `0.139` n `20`; unknown avg `184.8896` n `970`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1482`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1407`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0715`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0654`, n `668`, weak_sample_signal
