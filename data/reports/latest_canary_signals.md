# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T04:37:33.608170+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0138` n `13`; crypto_alt avg `0.024` n `240`; crypto_major avg `-0.0891` n `8`; equity avg `-0.0078` n `170`; fx avg `-0.0016` n `6`; index avg `0.0022` n `27`; metal avg `-0.0068` n `21`; unknown avg `0.2179` n `1270`
- 1h: commodity avg `-0.0786` n `13`; crypto_alt avg `0.0733` n `240`; crypto_major avg `0.0782` n `8`; equity avg `0.0327` n `170`; fx avg `-0.0023` n `6`; index avg `0.0046` n `27`; metal avg `0.0018` n `21`; unknown avg `0.485` n `1232`
- 4h: commodity avg `-0.0688` n `13`; crypto_alt avg `1.0206` n `240`; crypto_major avg `0.8299` n `8`; equity avg `0.1106` n `170`; fx avg `0.0066` n `6`; index avg `0.0169` n `27`; metal avg `0.0378` n `21`; unknown avg `5.3182` n `1227`
- 24h: commodity avg `-0.069` n `13`; crypto_alt avg `3.2995` n `240`; crypto_major avg `5.3391` n `8`; equity avg `3.6573` n `170`; fx avg `0.0088` n `6`; index avg `0.2836` n `27`; metal avg `0.1047` n `21`; unknown avg `215.6789` n `947`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1137`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0773`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0729`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0706`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0693`, n `668`, weak_sample_signal
