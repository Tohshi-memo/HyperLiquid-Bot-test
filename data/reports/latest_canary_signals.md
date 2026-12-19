# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T23:37:29.284294+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0047` n `13`; crypto_alt avg `-0.0326` n `240`; crypto_major avg `0.0299` n `8`; equity avg `0.0075` n `170`; fx avg `-0.002` n `6`; index avg `0.0007` n `27`; metal avg `-0.0006` n `21`; unknown avg `0.2561` n `1290`
- 1h: commodity avg `0.0076` n `13`; crypto_alt avg `-0.1524` n `240`; crypto_major avg `0.0395` n `8`; equity avg `0.0177` n `170`; fx avg `-0.0032` n `6`; index avg `0.0004` n `27`; metal avg `-0.0033` n `21`; unknown avg `0.204` n `1256`
- 4h: commodity avg `0.0406` n `13`; crypto_alt avg `0.519` n `240`; crypto_major avg `0.3201` n `8`; equity avg `0.0325` n `170`; fx avg `0.0037` n `6`; index avg `0.006` n `27`; metal avg `0.002` n `21`; unknown avg `4.2505` n `1098`
- 24h: commodity avg `-0.0446` n `13`; crypto_alt avg `1.9237` n `240`; crypto_major avg `2.531` n `8`; equity avg `0.2784` n `170`; fx avg `0.0063` n `6`; index avg `0.0142` n `27`; metal avg `0.0362` n `21`; unknown avg `10.3988` n `939`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0722`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0661`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0624`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0602`, n `668`, weak_sample_signal
