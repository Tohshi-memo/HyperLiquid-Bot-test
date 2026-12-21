# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T09:22:33.764735+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0568` n `13`; crypto_alt avg `0.0883` n `240`; crypto_major avg `0.0918` n `8`; equity avg `0.0211` n `170`; fx avg `0.0145` n `6`; index avg `0.0036` n `27`; metal avg `-0.0093` n `21`; unknown avg `0.0056` n `1287`
- 1h: commodity avg `-0.0442` n `13`; crypto_alt avg `-0.2259` n `240`; crypto_major avg `-0.3101` n `8`; equity avg `0.0989` n `170`; fx avg `0.042` n `6`; index avg `0.0228` n `27`; metal avg `0.0203` n `21`; unknown avg `-0.1897` n `1221`
- 4h: commodity avg `-0.2691` n `13`; crypto_alt avg `-0.7085` n `240`; crypto_major avg `-0.5838` n `8`; equity avg `0.1847` n `170`; fx avg `0.0104` n `6`; index avg `0.0039` n `27`; metal avg `-0.2205` n `21`; unknown avg `-0.1432` n `1029`
- 24h: commodity avg `-0.1906` n `13`; crypto_alt avg `-2.7764` n `240`; crypto_major avg `-2.0953` n `8`; equity avg `1.2192` n `170`; fx avg `-0.126` n `6`; index avg `0.0962` n `27`; metal avg `-0.0601` n `21`; unknown avg `0.8925` n `883`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1154`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0678`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0644`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0632`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0587`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0566`, n `668`, weak_sample_signal
