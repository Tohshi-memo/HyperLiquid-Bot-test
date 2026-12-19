# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T16:37:29.486866+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0022` n `13`; crypto_alt avg `-0.02` n `240`; crypto_major avg `0.0246` n `8`; equity avg `0.0138` n `170`; fx avg `-0.0018` n `6`; index avg `0.0006` n `27`; metal avg `-0.005` n `21`; unknown avg `0.0172` n `1288`
- 1h: commodity avg `0.0029` n `13`; crypto_alt avg `0.0401` n `240`; crypto_major avg `-0.2081` n `8`; equity avg `-0.0456` n `170`; fx avg `0.0075` n `6`; index avg `-0.0015` n `27`; metal avg `-0.0052` n `21`; unknown avg `-0.1072` n `1250`
- 4h: commodity avg `0.039` n `13`; crypto_alt avg `0.1684` n `240`; crypto_major avg `0.2186` n `8`; equity avg `0.0189` n `170`; fx avg `0.0164` n `6`; index avg `0.0052` n `27`; metal avg `-0.0136` n `21`; unknown avg `-0.0155` n `1242`
- 24h: commodity avg `-0.0733` n `13`; crypto_alt avg `2.93` n `240`; crypto_major avg `3.5437` n `8`; equity avg `1.4101` n `170`; fx avg `0.0454` n `6`; index avg `0.035` n `27`; metal avg `0.123` n `21`; unknown avg `25.1948` n `947`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1149`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0805`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0712`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0704`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0688`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
