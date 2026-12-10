# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T20:52:31.527714+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0325` n `13`; crypto_alt avg `-0.2137` n `240`; crypto_major avg `-0.298` n `8`; equity avg `-0.2591` n `169`; fx avg `-0.0018` n `6`; index avg `-0.0252` n `27`; metal avg `-0.0165` n `21`; unknown avg `0.3344` n `1246`
- 1h: commodity avg `-0.0246` n `13`; crypto_alt avg `-0.628` n `240`; crypto_major avg `-0.7311` n `8`; equity avg `-0.2865` n `169`; fx avg `-0.0416` n `6`; index avg `-0.0386` n `27`; metal avg `-0.0717` n `21`; unknown avg `238.7724` n `1210`
- 4h: commodity avg `0.0822` n `13`; crypto_alt avg `-0.6139` n `240`; crypto_major avg `-0.8226` n `8`; equity avg `-1.247` n `169`; fx avg `-0.1294` n `6`; index avg `-0.145` n `27`; metal avg `-0.3439` n `21`; unknown avg `5.1689` n `1210`
- 24h: commodity avg `0.1026` n `13`; crypto_alt avg `-0.7568` n `240`; crypto_major avg `-2.8971` n `8`; equity avg `-2.9284` n `169`; fx avg `-0.2058` n `6`; index avg `-0.4244` n `27`; metal avg `-1.2909` n `21`; unknown avg `547.73` n `1038`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1721`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1442`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1277`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1005`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal
