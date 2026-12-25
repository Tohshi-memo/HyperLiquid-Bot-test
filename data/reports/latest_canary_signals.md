# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T02:22:34.243494+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.006` n `13`; crypto_alt avg `-0.1862` n `240`; crypto_major avg `-0.1742` n `8`; equity avg `-0.0391` n `198`; fx avg `-0.0013` n `6`; index avg `0.0005` n `27`; metal avg `0.0014` n `21`; unknown avg `0.0732` n `1366`
- 1h: commodity avg `-0.0264` n `13`; crypto_alt avg `0.2059` n `240`; crypto_major avg `0.1639` n `8`; equity avg `-0.0436` n `198`; fx avg `-0.0036` n `6`; index avg `-0.0009` n `27`; metal avg `0.003` n `21`; unknown avg `-0.622` n `1348`
- 4h: commodity avg `-0.0176` n `13`; crypto_alt avg `0.1584` n `240`; crypto_major avg `0.3529` n `8`; equity avg `0.0256` n `198`; fx avg `-0.0121` n `6`; index avg `-0.0035` n `27`; metal avg `-0.0085` n `21`; unknown avg `1.2711` n `1330`
- 24h: commodity avg `-0.5296` n `13`; crypto_alt avg `2.1505` n `240`; crypto_major avg `2.7254` n `8`; equity avg `0.8093` n `197`; fx avg `0.0305` n `6`; index avg `0.0198` n `27`; metal avg `0.2079` n `21`; unknown avg `0.8863` n `1092`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1343`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1261`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0719`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.06`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0566`, n `668`, weak_sample_signal
