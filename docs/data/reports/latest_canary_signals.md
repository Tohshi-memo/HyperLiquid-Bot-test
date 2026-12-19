# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T14:22:30.160264+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0045` n `13`; crypto_alt avg `0.0549` n `240`; crypto_major avg `0.1163` n `8`; equity avg `0.0076` n `170`; fx avg `0.0007` n `6`; index avg `-0.0037` n `27`; metal avg `-0.0013` n `21`; unknown avg `0.599` n `1288`
- 1h: commodity avg `0.0018` n `13`; crypto_alt avg `-0.0486` n `240`; crypto_major avg `0.0787` n `8`; equity avg `0.015` n `170`; fx avg `0.003` n `6`; index avg `-0.0086` n `27`; metal avg `0.0144` n `21`; unknown avg `0.1874` n `1268`
- 4h: commodity avg `0.0158` n `13`; crypto_alt avg `-0.1659` n `240`; crypto_major avg `0.2184` n `8`; equity avg `0.0646` n `170`; fx avg `0.0038` n `6`; index avg `-0.0033` n `27`; metal avg `-0.0098` n `21`; unknown avg `0.6787` n `1256`
- 24h: commodity avg `-0.1561` n `13`; crypto_alt avg `4.5803` n `240`; crypto_major avg `6.4653` n `8`; equity avg `3.0156` n `170`; fx avg `-0.0267` n `6`; index avg `0.1971` n `27`; metal avg `0.2732` n `21`; unknown avg `9.8489` n `953`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0737`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0648`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
