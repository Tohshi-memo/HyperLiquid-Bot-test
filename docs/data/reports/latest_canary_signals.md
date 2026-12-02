# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T22:52:25.382064+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0062` n `13`; crypto_alt avg `-0.0152` n `240`; crypto_major avg `-0.0159` n `8`; equity avg `-0.0163` n `168`; fx avg `-0.0023` n `6`; index avg `-0.0005` n `27`; metal avg `-0.0001` n `21`; unknown avg `1.3107` n `1267`
- 1h: commodity avg `-0.0002` n `13`; crypto_alt avg `0.2957` n `240`; crypto_major avg `0.1136` n `8`; equity avg `-0.0142` n `168`; fx avg `0.0114` n `6`; index avg `-0.0038` n `27`; metal avg `0.0044` n `21`; unknown avg `22.9867` n `1221`
- 4h: commodity avg `-0.1273` n `13`; crypto_alt avg `-0.053` n `240`; crypto_major avg `-0.4174` n `8`; equity avg `-0.4544` n `168`; fx avg `0.0043` n `6`; index avg `-0.0456` n `27`; metal avg `0.0077` n `21`; unknown avg `144.9631` n `1147`
- 24h: commodity avg `0.1782` n `13`; crypto_alt avg `0.0539` n `240`; crypto_major avg `-0.7608` n `8`; equity avg `0.5922` n `168`; fx avg `-0.0613` n `6`; index avg `0.0145` n `27`; metal avg `0.8107` n `21`; unknown avg `166.8041` n `1030`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0633`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0599`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0555`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0544`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0499`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0475`, n `668`, weak_sample_signal
