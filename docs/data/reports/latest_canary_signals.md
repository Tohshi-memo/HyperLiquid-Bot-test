# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T10:07:28.296218+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0062` n `13`; crypto_alt avg `-0.1529` n `240`; crypto_major avg `-0.2523` n `8`; equity avg `-0.2233` n `169`; fx avg `0.007` n `6`; index avg `-0.0247` n `27`; metal avg `-0.0182` n `21`; unknown avg `0.6367` n `1254`
- 1h: commodity avg `0.0272` n `13`; crypto_alt avg `0.0546` n `240`; crypto_major avg `-0.1706` n `8`; equity avg `-0.5787` n `169`; fx avg `0.017` n `6`; index avg `-0.059` n `27`; metal avg `-0.0181` n `21`; unknown avg `0.6024` n `1256`
- 4h: commodity avg `0.2563` n `13`; crypto_alt avg `0.4063` n `240`; crypto_major avg `-0.2067` n `8`; equity avg `-0.4488` n `169`; fx avg `-0.0051` n `6`; index avg `-0.0299` n `27`; metal avg `-0.0937` n `21`; unknown avg `2.4389` n `1198`
- 24h: commodity avg `-0.6521` n `13`; crypto_alt avg `0.8298` n `240`; crypto_major avg `-2.4905` n `8`; equity avg `2.7772` n `169`; fx avg `0.1172` n `6`; index avg `0.0149` n `27`; metal avg `-0.2184` n `21`; unknown avg `11.2324` n `1130`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1233`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1121`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1065`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1043`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1039`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1004`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0967`, n `668`, weak_sample_signal
- news_risk_score -> unknown_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
