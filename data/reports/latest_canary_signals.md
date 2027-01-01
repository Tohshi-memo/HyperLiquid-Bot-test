# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T14:52:28.616443+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.018` n `13`; crypto_alt avg `0.16` n `240`; crypto_major avg `0.1387` n `8`; equity avg `0.0436` n `212`; fx avg `-0.0017` n `6`; index avg `-0.0176` n `27`; metal avg `-0.0004` n `21`; unknown avg `0.7721` n `1509`
- 1h: commodity avg `0.0233` n `13`; crypto_alt avg `-0.6038` n `240`; crypto_major avg `-0.7854` n `8`; equity avg `-0.1352` n `212`; fx avg `0.0066` n `6`; index avg `-0.0352` n `27`; metal avg `-0.017` n `21`; unknown avg `2.6964` n `1481`
- 4h: commodity avg `-0.0519` n `13`; crypto_alt avg `0.2031` n `240`; crypto_major avg `-0.3756` n `8`; equity avg `-0.0854` n `212`; fx avg `0.0042` n `6`; index avg `-0.0263` n `27`; metal avg `-0.0325` n `21`; unknown avg `1.0728` n `1459`
- 24h: commodity avg `0.0395` n `13`; crypto_alt avg `0.1866` n `240`; crypto_major avg `-1.0833` n `8`; equity avg `-0.1522` n `212`; fx avg `-0.0008` n `6`; index avg `-0.0747` n `27`; metal avg `-0.2987` n `21`; unknown avg `-0.0236` n `1060`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1473`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1375`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.13`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1286`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1244`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1145`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
