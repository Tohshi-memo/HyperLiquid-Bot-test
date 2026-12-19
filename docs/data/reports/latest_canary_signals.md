# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T09:07:31.553471+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0049` n `13`; crypto_alt avg `0.0998` n `240`; crypto_major avg `-0.0492` n `8`; equity avg `-0.0186` n `170`; fx avg `-0.0007` n `6`; index avg `-0.0005` n `27`; metal avg `0.001` n `21`; unknown avg `0.1165` n `1236`
- 1h: commodity avg `0.0047` n `13`; crypto_alt avg `0.2402` n `240`; crypto_major avg `-0.177` n `8`; equity avg `-0.0564` n `170`; fx avg `-0.0113` n `6`; index avg `-0.0049` n `27`; metal avg `0.0102` n `21`; unknown avg `0.2505` n `1236`
- 4h: commodity avg `-0.015` n `13`; crypto_alt avg `0.5689` n `240`; crypto_major avg `0.6212` n `8`; equity avg `0.0327` n `170`; fx avg `-0.0195` n `6`; index avg `0.0016` n `27`; metal avg `0.0189` n `21`; unknown avg `0.0156` n `1182`
- 24h: commodity avg `0.2015` n `13`; crypto_alt avg `4.573` n `240`; crypto_major avg `6.0586` n `8`; equity avg `3.4478` n `170`; fx avg `-0.0597` n `6`; index avg `0.2623` n `27`; metal avg `0.23` n `21`; unknown avg `206.7458` n `989`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1181`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.073`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
