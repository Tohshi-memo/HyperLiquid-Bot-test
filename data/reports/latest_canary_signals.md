# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T14:37:27.785480+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0216` n `13`; crypto_alt avg `-0.2268` n `240`; crypto_major avg `-0.3788` n `8`; equity avg `0.2777` n `169`; fx avg `-0.0059` n `6`; index avg `0.0131` n `27`; metal avg `0.0493` n `21`; unknown avg `-0.288` n `1278`
- 1h: commodity avg `-0.0789` n `13`; crypto_alt avg `-0.4229` n `240`; crypto_major avg `-0.7823` n `8`; equity avg `0.4437` n `169`; fx avg `0.0009` n `6`; index avg `0.0498` n `27`; metal avg `0.022` n `21`; unknown avg `0.7231` n `1264`
- 4h: commodity avg `0.1351` n `13`; crypto_alt avg `0.3233` n `240`; crypto_major avg `0.566` n `8`; equity avg `0.6707` n `169`; fx avg `0.0285` n `6`; index avg `0.0717` n `27`; metal avg `-0.0417` n `21`; unknown avg `75.5907` n `1252`
- 24h: commodity avg `-0.3636` n `13`; crypto_alt avg `-3.1777` n `240`; crypto_major avg `-3.1437` n `8`; equity avg `-2.0553` n `169`; fx avg `0.1654` n `6`; index avg `-0.2373` n `27`; metal avg `-0.0558` n `21`; unknown avg `84.3837` n `1117`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1579`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1435`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1246`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1125`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1045`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
