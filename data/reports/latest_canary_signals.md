# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T06:22:27.368044+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0469` n `13`; crypto_alt avg `0.0303` n `240`; crypto_major avg `0.1455` n `8`; equity avg `0.0086` n `170`; fx avg `-0.0038` n `6`; index avg `-0.0033` n `27`; metal avg `0.0146` n `21`; unknown avg `0.2907` n `1285`
- 1h: commodity avg `-0.1423` n `13`; crypto_alt avg `0.1977` n `240`; crypto_major avg `0.4281` n `8`; equity avg `0.0563` n `170`; fx avg `0.0132` n `6`; index avg `-0.0013` n `27`; metal avg `-0.0488` n `21`; unknown avg `0.9293` n `1245`
- 4h: commodity avg `-0.1662` n `13`; crypto_alt avg `-0.0762` n `240`; crypto_major avg `-0.4973` n `8`; equity avg `0.9508` n `170`; fx avg `-0.0518` n `6`; index avg `0.0929` n `27`; metal avg `-0.0626` n `21`; unknown avg `0.1725` n `1219`
- 24h: commodity avg `-0.0548` n `13`; crypto_alt avg `-2.0987` n `240`; crypto_major avg `-1.1853` n `8`; equity avg `0.9286` n `170`; fx avg `-0.1087` n `6`; index avg `0.0882` n `27`; metal avg `0.1013` n `21`; unknown avg `1.1502` n `978`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0727`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0694`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0643`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0567`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0555`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0544`, n `668`, weak_sample_signal
