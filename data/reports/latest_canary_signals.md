# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T16:52:33.016930+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1145` n `13`; crypto_alt avg `0.4195` n `240`; crypto_major avg `0.3901` n `8`; equity avg `0.1769` n `188`; fx avg `-0.0014` n `6`; index avg `0.0023` n `27`; metal avg `0.0078` n `21`; unknown avg `1.3968` n `1292`
- 1h: commodity avg `0.0949` n `13`; crypto_alt avg `0.1718` n `240`; crypto_major avg `0.1418` n `8`; equity avg `-0.0696` n `188`; fx avg `-0.0104` n `6`; index avg `-0.0417` n `27`; metal avg `-0.0018` n `21`; unknown avg `0.6442` n `1256`
- 4h: commodity avg `0.2032` n `13`; crypto_alt avg `-0.4576` n `240`; crypto_major avg `0.2293` n `8`; equity avg `-0.7027` n `187`; fx avg `-0.0042` n `6`; index avg `-0.1265` n `27`; metal avg `-0.0994` n `21`; unknown avg `-0.3196` n `1256`
- 24h: commodity avg `0.1812` n `13`; crypto_alt avg `-3.3126` n `240`; crypto_major avg `-2.3963` n `8`; equity avg `-0.1128` n `187`; fx avg `-0.1098` n `6`; index avg `-0.0314` n `27`; metal avg `-0.1931` n `21`; unknown avg `-1.4483` n `858`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0836`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0776`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0722`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0579`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0571`, n `668`, weak_sample_signal
