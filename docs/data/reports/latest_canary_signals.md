# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T23:52:31.117420+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0064` n `13`; crypto_alt avg `0.0199` n `240`; crypto_major avg `0.0199` n `8`; equity avg `-0.0022` n `170`; fx avg `-0.0016` n `6`; index avg `-0.0011` n `27`; metal avg `0.0002` n `21`; unknown avg `0.0994` n `1292`
- 1h: commodity avg `-0.0064` n `13`; crypto_alt avg `-0.1814` n `240`; crypto_major avg `0.0294` n `8`; equity avg `0.0105` n `170`; fx avg `-0.0043` n `6`; index avg `-0.0009` n `27`; metal avg `0.0014` n `21`; unknown avg `-0.0374` n `1264`
- 4h: commodity avg `0.0329` n `13`; crypto_alt avg `0.7038` n `240`; crypto_major avg `0.4886` n `8`; equity avg `0.0107` n `170`; fx avg `0.0034` n `6`; index avg `0.001` n `27`; metal avg `-0.0011` n `21`; unknown avg `3.9507` n `1098`
- 24h: commodity avg `-0.0477` n `13`; crypto_alt avg `1.8255` n `240`; crypto_major avg `2.5105` n `8`; equity avg `0.224` n `170`; fx avg `0.0054` n `6`; index avg `0.0123` n `27`; metal avg `0.0261` n `21`; unknown avg `10.241` n `939`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0637`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0635`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0616`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
