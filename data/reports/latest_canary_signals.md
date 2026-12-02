# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T13:22:43.141787+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0717` n `13`; crypto_alt avg `0.1479` n `240`; crypto_major avg `0.1542` n `8`; equity avg `0.2065` n `168`; fx avg `-0.0029` n `6`; index avg `0.0259` n `27`; metal avg `0.1534` n `21`; unknown avg `0.1867` n `1265`
- 1h: commodity avg `-0.1983` n `13`; crypto_alt avg `-0.0268` n `240`; crypto_major avg `-0.3481` n `8`; equity avg `-0.0131` n `168`; fx avg `-0.0396` n `6`; index avg `-0.0002` n `27`; metal avg `0.079` n `21`; unknown avg `0.012` n `1259`
- 4h: commodity avg `-0.0265` n `13`; crypto_alt avg `0.3508` n `240`; crypto_major avg `-0.2143` n `8`; equity avg `0.3032` n `168`; fx avg `-0.0207` n `6`; index avg `0.0418` n `27`; metal avg `0.2131` n `21`; unknown avg `124.9257` n `1207`
- 24h: commodity avg `0.7339` n `13`; crypto_alt avg `-0.462` n `240`; crypto_major avg `-1.1853` n `8`; equity avg `-0.1804` n `168`; fx avg `0.023` n `6`; index avg `0.0365` n `27`; metal avg `0.0559` n `21`; unknown avg `4.9058` n `1098`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1016`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0702`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0636`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0544`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0536`, n `668`, weak_sample_signal
