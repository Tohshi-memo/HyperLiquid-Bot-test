# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T20:22:35.864786+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.067` n `13`; crypto_alt avg `-0.0382` n `239`; crypto_major avg `-0.0231` n `8`; equity avg `-0.0167` n `168`; fx avg `-0.0021` n `6`; index avg `0.0128` n `27`; metal avg `0.0184` n `21`; unknown avg `1.5236` n `1265`
- 1h: commodity avg `0.07` n `13`; crypto_alt avg `-0.2691` n `239`; crypto_major avg `-0.2047` n `8`; equity avg `0.0007` n `168`; fx avg `-0.0022` n `6`; index avg `0.0046` n `27`; metal avg `-0.0007` n `21`; unknown avg `5.7954` n `1255`
- 4h: commodity avg `-0.3805` n `13`; crypto_alt avg `-0.4402` n `239`; crypto_major avg `-0.8681` n `8`; equity avg `0.0595` n `168`; fx avg `0.015` n `6`; index avg `0.0252` n `27`; metal avg `-0.0247` n `21`; unknown avg `5.1792` n `1253`
- 24h: commodity avg `-0.3937` n `13`; crypto_alt avg `-1.1279` n `239`; crypto_major avg `-1.7793` n `8`; equity avg `1.6341` n `168`; fx avg `-0.249` n `6`; index avg `0.2397` n `27`; metal avg `-0.4617` n `21`; unknown avg `301.3935` n `1027`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1053`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0977`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0673`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0646`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0487`, n `668`, weak_sample_signal
