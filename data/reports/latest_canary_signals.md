# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T01:22:28.545082+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0019` n `13`; crypto_alt avg `-0.1528` n `240`; crypto_major avg `-0.1502` n `8`; equity avg `-0.0181` n `170`; fx avg `-0.0013` n `6`; index avg `-0.0063` n `27`; metal avg `-0.002` n `21`; unknown avg `0.0461` n `1288`
- 1h: commodity avg `0.0086` n `13`; crypto_alt avg `-0.0734` n `240`; crypto_major avg `0.0682` n `8`; equity avg `-0.0281` n `170`; fx avg `-0.0016` n `6`; index avg `-0.0101` n `27`; metal avg `-0.0049` n `21`; unknown avg `1.7726` n `1272`
- 4h: commodity avg `0.0222` n `13`; crypto_alt avg `0.1957` n `240`; crypto_major avg `-0.1354` n `8`; equity avg `-0.1003` n `170`; fx avg `-0.0012` n `6`; index avg `-0.0147` n `27`; metal avg `-0.01` n `21`; unknown avg `-0.3456` n `1230`
- 24h: commodity avg `-0.0468` n `13`; crypto_alt avg `1.0878` n `240`; crypto_major avg `1.2779` n `8`; equity avg `0.0198` n `170`; fx avg `0.0041` n `6`; index avg `0.0071` n `27`; metal avg `0.0126` n `21`; unknown avg `5.0836` n `931`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0646`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0643`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0599`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0589`, n `668`, weak_sample_signal
