# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T21:22:29.132193+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.017` n `13`; crypto_alt avg `-0.1635` n `240`; crypto_major avg `-0.223` n `8`; equity avg `-0.3797` n `169`; fx avg `-0.0366` n `6`; index avg `-0.0352` n `27`; metal avg `-0.0406` n `21`; unknown avg `10.3367` n `1270`
- 1h: commodity avg `-0.0632` n `13`; crypto_alt avg `-0.5508` n `240`; crypto_major avg `-0.7109` n `8`; equity avg `-0.8268` n `169`; fx avg `-0.0153` n `6`; index avg `-0.0684` n `27`; metal avg `-0.1107` n `21`; unknown avg `135.4761` n `1196`
- 4h: commodity avg `-0.0879` n `13`; crypto_alt avg `-0.7604` n `240`; crypto_major avg `-1.0251` n `8`; equity avg `-1.9562` n `169`; fx avg `-0.1103` n `6`; index avg `-0.2046` n `27`; metal avg `-0.3927` n `21`; unknown avg `2.7079` n `1180`
- 24h: commodity avg `0.0238` n `13`; crypto_alt avg `-1.2122` n `240`; crypto_major avg `-3.4388` n `8`; equity avg `-4.4665` n `169`; fx avg `-0.1887` n `6`; index avg `-0.5423` n `27`; metal avg `-1.3574` n `21`; unknown avg `553.8821` n `1054`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1731`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1475`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.131`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1047`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0819`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0713`, n `668`, weak_sample_signal
