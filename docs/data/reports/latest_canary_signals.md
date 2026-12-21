# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T13:52:32.104289+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0977` n `13`; crypto_alt avg `-0.0656` n `240`; crypto_major avg `0.0019` n `8`; equity avg `-0.1978` n `186`; fx avg `0.0099` n `6`; index avg `-0.0922` n `27`; metal avg `-0.0663` n `21`; unknown avg `0.5672` n `1291`
- 1h: commodity avg `0.1838` n `13`; crypto_alt avg `-0.1923` n `240`; crypto_major avg `-0.1723` n `8`; equity avg `-0.1876` n `186`; fx avg `0.0156` n `6`; index avg `-0.0975` n `27`; metal avg `-0.1201` n `21`; unknown avg `-0.1526` n `1275`
- 4h: commodity avg `0.3921` n `13`; crypto_alt avg `-0.8939` n `240`; crypto_major avg `-0.8078` n `8`; equity avg `-0.8529` n `186`; fx avg `0.058` n `6`; index avg `-0.1331` n `27`; metal avg `-0.2041` n `21`; unknown avg `0.2293` n `1237`
- 24h: commodity avg `0.15` n `13`; crypto_alt avg `-4.5026` n `240`; crypto_major avg `-4.2299` n `8`; equity avg `0.1878` n `186`; fx avg `-0.0795` n `6`; index avg `-0.0166` n `27`; metal avg `-0.2398` n `21`; unknown avg `-0.0569` n `861`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1221`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0706`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0573`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0558`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0557`, n `668`, weak_sample_signal
