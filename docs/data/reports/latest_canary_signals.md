# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T03:07:28.193824+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0123` n `13`; crypto_alt avg `-0.1521` n `240`; crypto_major avg `-0.0339` n `8`; equity avg `-0.0592` n `198`; fx avg `0.0016` n `6`; index avg `-0.005` n `27`; metal avg `-0.002` n `21`; unknown avg `2.9984` n `1348`
- 1h: commodity avg `-0.0252` n `13`; crypto_alt avg `-0.3992` n `240`; crypto_major avg `-0.3947` n `8`; equity avg `-0.1838` n `198`; fx avg `-0.0024` n `6`; index avg `-0.0044` n `27`; metal avg `-0.0072` n `21`; unknown avg `7.2608` n `1352`
- 4h: commodity avg `-0.0507` n `13`; crypto_alt avg `-0.0798` n `240`; crypto_major avg `0.261` n `8`; equity avg `-0.164` n `198`; fx avg `-0.015` n `6`; index avg `-0.0108` n `27`; metal avg `-0.0057` n `21`; unknown avg `7.7583` n `1336`
- 24h: commodity avg `-0.5056` n `13`; crypto_alt avg `2.0606` n `240`; crypto_major avg `2.722` n `8`; equity avg `0.5973` n `197`; fx avg `0.039` n `6`; index avg `0.0097` n `27`; metal avg `0.1186` n `21`; unknown avg `1.3988` n `1092`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1353`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1099`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0707`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0624`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
