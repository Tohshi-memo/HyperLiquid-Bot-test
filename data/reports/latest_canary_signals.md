# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T23:07:29.280385+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0034` n `13`; crypto_alt avg `-0.0757` n `240`; crypto_major avg `-0.0034` n `8`; equity avg `-0.0036` n `170`; fx avg `-0.0008` n `6`; index avg `-0.001` n `27`; metal avg `0.0001` n `21`; unknown avg `0.0715` n `1264`
- 1h: commodity avg `0.018` n `13`; crypto_alt avg `0.0941` n `240`; crypto_major avg `0.1626` n `8`; equity avg `-0.0028` n `170`; fx avg `-0.0026` n `6`; index avg `-0.0012` n `27`; metal avg `0.0016` n `21`; unknown avg `0.0952` n `1256`
- 4h: commodity avg `0.0315` n `13`; crypto_alt avg `0.8462` n `240`; crypto_major avg `0.6562` n `8`; equity avg `0.0721` n `170`; fx avg `0.0035` n `6`; index avg `0.0098` n `27`; metal avg `0.0012` n `21`; unknown avg `9.1534` n `1098`
- 24h: commodity avg `-0.0514` n `13`; crypto_alt avg `2.2056` n `240`; crypto_major avg `2.7074` n `8`; equity avg `0.2744` n `170`; fx avg `0.0058` n `6`; index avg `0.0187` n `27`; metal avg `0.0328` n `21`; unknown avg `10.4831` n `939`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1109`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0719`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0667`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
