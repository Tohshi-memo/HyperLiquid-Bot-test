# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T08:37:52.776769+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0209` n `13`; crypto_alt avg `0.1882` n `240`; crypto_major avg `0.1374` n `8`; equity avg `-0.0144` n `170`; fx avg `-0.0033` n `6`; index avg `-0.0042` n `27`; metal avg `0.0019` n `21`; unknown avg `0.404` n `1278`
- 1h: commodity avg `0.0199` n `13`; crypto_alt avg `0.446` n `240`; crypto_major avg `0.5` n `8`; equity avg `0.0038` n `170`; fx avg `-0.0127` n `6`; index avg `-0.0005` n `27`; metal avg `0.0173` n `21`; unknown avg `1.7041` n `1224`
- 4h: commodity avg `-0.0359` n `13`; crypto_alt avg `0.7577` n `240`; crypto_major avg `0.9461` n `8`; equity avg `0.1192` n `170`; fx avg `-0.0167` n `6`; index avg `0.0077` n `27`; metal avg `0.0212` n `21`; unknown avg `0.921` n `1202`
- 24h: commodity avg `0.071` n `13`; crypto_alt avg `4.4528` n `240`; crypto_major avg `6.4876` n `8`; equity avg `3.4326` n `170`; fx avg `-0.0267` n `6`; index avg `0.2598` n `27`; metal avg `0.1661` n `21`; unknown avg `207.0287` n `993`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1171`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0807`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0722`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0692`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0686`, n `668`, weak_sample_signal
