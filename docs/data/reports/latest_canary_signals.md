# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T01:52:33.092727+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0125` n `13`; crypto_alt avg `-0.1747` n `240`; crypto_major avg `-0.0973` n `8`; equity avg `0.0043` n `198`; fx avg `0.0008` n `6`; index avg `0.0009` n `27`; metal avg `0.0161` n `21`; unknown avg `0.4726` n `1376`
- 1h: commodity avg `-0.0223` n `13`; crypto_alt avg `-0.1182` n `240`; crypto_major avg `-0.0743` n `8`; equity avg `0.0013` n `198`; fx avg `0.0031` n `6`; index avg `-0.0044` n `27`; metal avg `0.0195` n `21`; unknown avg `6.7009` n `1352`
- 4h: commodity avg `-0.0781` n `13`; crypto_alt avg `0.5087` n `240`; crypto_major avg `0.1899` n `8`; equity avg `-0.0114` n `198`; fx avg `0.0247` n `6`; index avg `-0.0012` n `27`; metal avg `-0.0339` n `21`; unknown avg `132.6752` n `1286`
- 24h: commodity avg `0.0722` n `13`; crypto_alt avg `0.4276` n `240`; crypto_major avg `0.3415` n `8`; equity avg `-0.3842` n `198`; fx avg `0.0068` n `6`; index avg `-0.0521` n `27`; metal avg `0.0614` n `21`; unknown avg `161.3857` n `1076`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1143`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0701`, n `668`, weak_sample_signal
