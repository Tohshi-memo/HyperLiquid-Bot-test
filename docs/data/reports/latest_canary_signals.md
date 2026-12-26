# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T00:41:14.056441+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0009` n `13`; crypto_alt avg `0.1677` n `240`; crypto_major avg `0.2309` n `8`; equity avg `0.0001` n `198`; fx avg `-0.0008` n `6`; index avg `0.0023` n `27`; metal avg `0.0072` n `21`; unknown avg `-0.2116` n `1376`
- 1h: commodity avg `0.0136` n `13`; crypto_alt avg `0.2276` n `240`; crypto_major avg `-0.0667` n `8`; equity avg `-0.015` n `198`; fx avg `0.0032` n `6`; index avg `0.0005` n `27`; metal avg `-0.0562` n `21`; unknown avg `0.5944` n `1328`
- 4h: commodity avg `-0.0356` n `13`; crypto_alt avg `0.833` n `240`; crypto_major avg `0.5812` n `8`; equity avg `0.0879` n `198`; fx avg `0.0371` n `6`; index avg `0.0115` n `27`; metal avg `-0.0403` n `21`; unknown avg `150.6667` n `1142`
- 24h: commodity avg `0.0885` n `13`; crypto_alt avg `0.4971` n `240`; crypto_major avg `0.6158` n `8`; equity avg `-0.305` n `198`; fx avg `-0.0064` n `6`; index avg `-0.0345` n `27`; metal avg `0.0432` n `21`; unknown avg `160.727` n `1076`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1151`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0841`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
