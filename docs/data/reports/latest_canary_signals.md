# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T00:22:28.954677+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0055` n `13`; crypto_alt avg `-0.0651` n `240`; crypto_major avg `-0.1109` n `8`; equity avg `-0.0088` n `170`; fx avg `0.0` n `6`; index avg `-0.0038` n `27`; metal avg `0.0006` n `21`; unknown avg `-0.1276` n `1280`
- 1h: commodity avg `-0.0113` n `13`; crypto_alt avg `-0.1219` n `240`; crypto_major avg `-0.264` n `8`; equity avg `-0.0005` n `170`; fx avg `-0.0008` n `6`; index avg `0.001` n `27`; metal avg `0.0019` n `21`; unknown avg `-0.081` n `1250`
- 4h: commodity avg `0.0301` n `13`; crypto_alt avg `0.8706` n `240`; crypto_major avg `0.2961` n `8`; equity avg `0.021` n `170`; fx avg `0.0048` n `6`; index avg `0.0033` n `27`; metal avg `0.0046` n `21`; unknown avg `-0.0177` n `1098`
- 24h: commodity avg `-0.061` n `13`; crypto_alt avg `1.7458` n `240`; crypto_major avg `2.0411` n `8`; equity avg `0.1695` n `170`; fx avg `0.0081` n `6`; index avg `0.0168` n `27`; metal avg `0.0341` n `21`; unknown avg `5.7451` n `931`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1151`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0624`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0614`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0602`, n `668`, weak_sample_signal
