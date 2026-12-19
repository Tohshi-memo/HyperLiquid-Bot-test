# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T08:22:26.622468+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0049` n `13`; crypto_alt avg `0.0837` n `240`; crypto_major avg `0.0553` n `8`; equity avg `0.0066` n `170`; fx avg `-0.0068` n `6`; index avg `0.0015` n `27`; metal avg `0.0099` n `21`; unknown avg `0.1646` n `1280`
- 1h: commodity avg `0.0287` n `13`; crypto_alt avg `0.2497` n `240`; crypto_major avg `0.2618` n `8`; equity avg `0.0156` n `170`; fx avg `-0.0088` n `6`; index avg `0.0043` n `27`; metal avg `0.0193` n `21`; unknown avg `0.0805` n `1224`
- 4h: commodity avg `-0.0288` n `13`; crypto_alt avg `0.5892` n `240`; crypto_major avg `0.7178` n `8`; equity avg `0.1258` n `170`; fx avg `-0.015` n `6`; index avg `0.0141` n `27`; metal avg `0.0125` n `21`; unknown avg `0.7874` n `1200`
- 24h: commodity avg `0.0968` n `13`; crypto_alt avg `3.8342` n `240`; crypto_major avg `6.1106` n `8`; equity avg `3.5304` n `170`; fx avg `-0.014` n `6`; index avg `0.2732` n `27`; metal avg `0.1168` n `21`; unknown avg `206.9932` n `991`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1147`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
