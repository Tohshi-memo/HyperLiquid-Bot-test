# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T07:22:28.240541+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0656` n `13`; crypto_alt avg `0.0129` n `240`; crypto_major avg `0.0936` n `8`; equity avg `0.0118` n `170`; fx avg `0.0008` n `6`; index avg `-0.0046` n `27`; metal avg `-0.0181` n `21`; unknown avg `0.4066` n `1289`
- 1h: commodity avg `-0.0979` n `13`; crypto_alt avg `-0.1373` n `240`; crypto_major avg `0.1168` n `8`; equity avg `0.1196` n `170`; fx avg `-0.018` n `6`; index avg `0.0018` n `27`; metal avg `-0.0863` n `21`; unknown avg `-0.1679` n `1255`
- 4h: commodity avg `-0.1693` n `13`; crypto_alt avg `-0.1901` n `240`; crypto_major avg `0.0963` n `8`; equity avg `0.4819` n `170`; fx avg `-0.0525` n `6`; index avg `0.0286` n `27`; metal avg `-0.0114` n `21`; unknown avg `0.4034` n `1223`
- 24h: commodity avg `-0.1309` n `13`; crypto_alt avg `-2.0891` n `240`; crypto_major avg `-0.7757` n `8`; equity avg `1.1207` n `170`; fx avg `-0.1299` n `6`; index avg `0.0924` n `27`; metal avg `0.028` n `21`; unknown avg `1.0179` n `976`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0727`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0691`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0655`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0632`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0569`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0542`, n `668`, weak_sample_signal
