# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T17:22:34.022046+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0066` n `13`; crypto_alt avg `-0.189` n `240`; crypto_major avg `-0.2181` n `8`; equity avg `-0.0122` n `170`; fx avg `-0.0033` n `6`; index avg `-0.0053` n `27`; metal avg `-0.0075` n `21`; unknown avg `-0.044` n `1290`
- 1h: commodity avg `-0.0034` n `13`; crypto_alt avg `-0.4451` n `240`; crypto_major avg `-0.3769` n `8`; equity avg `-0.0066` n `170`; fx avg `-0.0008` n `6`; index avg `-0.0103` n `27`; metal avg `-0.0165` n `21`; unknown avg `1.1742` n `1272`
- 4h: commodity avg `0.0007` n `13`; crypto_alt avg `-0.3245` n `240`; crypto_major avg `-0.3153` n `8`; equity avg `-0.0457` n `170`; fx avg `0.0175` n `6`; index avg `-0.0214` n `27`; metal avg `0.0031` n `21`; unknown avg `0.1964` n `1246`
- 24h: commodity avg `-0.1127` n `13`; crypto_alt avg `2.3743` n `240`; crypto_major avg `3.5563` n `8`; equity avg `1.01` n `170`; fx avg `0.0439` n `6`; index avg `-0.0044` n `27`; metal avg `0.1483` n `21`; unknown avg `25.2921` n `947`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1154`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0709`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
