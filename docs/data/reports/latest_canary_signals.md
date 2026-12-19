# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T14:07:30.593710+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0015` n `13`; crypto_alt avg `-0.0455` n `240`; crypto_major avg `-0.0932` n `8`; equity avg `-0.0037` n `170`; fx avg `0.0` n `6`; index avg `-0.0035` n `27`; metal avg `0.0004` n `21`; unknown avg `0.4044` n `1274`
- 1h: commodity avg `0.0124` n `13`; crypto_alt avg `-0.1941` n `240`; crypto_major avg `-0.0994` n `8`; equity avg `0.0299` n `170`; fx avg `0.0033` n `6`; index avg `0.0007` n `27`; metal avg `-0.0101` n `21`; unknown avg `0.0063` n `1272`
- 4h: commodity avg `0.0229` n `13`; crypto_alt avg `-0.4192` n `240`; crypto_major avg `-0.0691` n `8`; equity avg `0.0379` n `170`; fx avg `-0.0014` n `6`; index avg `0.002` n `27`; metal avg `-0.0106` n `21`; unknown avg `0.5105` n `1252`
- 24h: commodity avg `-0.1252` n `13`; crypto_alt avg `4.7141` n `240`; crypto_major avg `6.697` n `8`; equity avg `3.2499` n `170`; fx avg `-0.0466` n `6`; index avg `0.2304` n `27`; metal avg `0.3248` n `21`; unknown avg `4.3559` n `951`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0758`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.07`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0699`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0649`, n `668`, weak_sample_signal
