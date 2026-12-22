# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T19:52:29.938635+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0289` n `13`; crypto_alt avg `0.0697` n `240`; crypto_major avg `0.0724` n `8`; equity avg `-0.1554` n `188`; fx avg `0.0028` n `6`; index avg `-0.0095` n `27`; metal avg `-0.0041` n `21`; unknown avg `1.4424` n `1366`
- 1h: commodity avg `0.0797` n `13`; crypto_alt avg `0.1869` n `240`; crypto_major avg `0.2954` n `8`; equity avg `-0.0339` n `188`; fx avg `0.0093` n `6`; index avg `-0.0101` n `27`; metal avg `0.0628` n `21`; unknown avg `2.5357` n `1342`
- 4h: commodity avg `-0.0786` n `13`; crypto_alt avg `-0.5366` n `240`; crypto_major avg `-0.1084` n `8`; equity avg `-0.0898` n `188`; fx avg `0.011` n `6`; index avg `0.0083` n `27`; metal avg `-0.1285` n `21`; unknown avg `49.374` n `1332`
- 24h: commodity avg `0.8728` n `13`; crypto_alt avg `-0.7005` n `240`; crypto_major avg `0.2669` n `8`; equity avg `-2.4828` n `188`; fx avg `0.0773` n `6`; index avg `-0.2006` n `27`; metal avg `-0.2534` n `21`; unknown avg `1.5035` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1292`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1211`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0709`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0655`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
