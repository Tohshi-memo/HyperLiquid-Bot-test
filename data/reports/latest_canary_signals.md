# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T06:07:35.192493+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0176` n `13`; crypto_alt avg `0.0528` n `240`; crypto_major avg `0.0462` n `8`; equity avg `0.0111` n `170`; fx avg `-0.0018` n `6`; index avg `-0.01` n `27`; metal avg `0.0152` n `21`; unknown avg `0.2414` n `1243`
- 1h: commodity avg `-0.0287` n `13`; crypto_alt avg `0.0104` n `240`; crypto_major avg `0.2192` n `8`; equity avg `-0.2303` n `170`; fx avg `0.0066` n `6`; index avg `-0.0404` n `27`; metal avg `0.0119` n `21`; unknown avg `0.8253` n `1241`
- 4h: commodity avg `-0.063` n `13`; crypto_alt avg `-0.4847` n `240`; crypto_major avg `-0.4784` n `8`; equity avg `-0.6284` n `170`; fx avg `0.0159` n `6`; index avg `-0.0374` n `27`; metal avg `-0.1644` n `21`; unknown avg `5.3424` n `1229`
- 24h: commodity avg `-0.1145` n `13`; crypto_alt avg `1.4785` n `240`; crypto_major avg `0.0469` n `8`; equity avg `1.1605` n `170`; fx avg `-0.0382` n `6`; index avg `0.1774` n `27`; metal avg `-0.0304` n `21`; unknown avg `514.813` n `1094`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1381`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1323`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1194`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1072`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
