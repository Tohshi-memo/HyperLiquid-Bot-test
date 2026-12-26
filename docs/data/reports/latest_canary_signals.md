# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T16:52:29.803197+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0103` n `13`; crypto_alt avg `0.0669` n `240`; crypto_major avg `0.0063` n `8`; equity avg `0.014` n `203`; fx avg `0.0` n `6`; index avg `0.0012` n `27`; metal avg `0.0006` n `21`; unknown avg `1.7052` n `1367`
- 1h: commodity avg `0.0273` n `13`; crypto_alt avg `-0.0861` n `240`; crypto_major avg `-0.0346` n `8`; equity avg `0.0493` n `203`; fx avg `0.0044` n `6`; index avg `0.0033` n `27`; metal avg `-0.0011` n `21`; unknown avg `1.323` n `1337`
- 4h: commodity avg `0.0185` n `13`; crypto_alt avg `0.0947` n `240`; crypto_major avg `0.2931` n `8`; equity avg `0.1223` n `203`; fx avg `0.0208` n `6`; index avg `-0.0043` n `27`; metal avg `0.0113` n `21`; unknown avg `0.6795` n `1333`
- 24h: commodity avg `-0.1375` n `13`; crypto_alt avg `-0.2242` n `240`; crypto_major avg `-0.3433` n `8`; equity avg `-0.0566` n `203`; fx avg `0.0492` n `6`; index avg `0.0045` n `27`; metal avg `-0.0227` n `21`; unknown avg `112.6731` n `1039`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0977`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0858`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0757`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
