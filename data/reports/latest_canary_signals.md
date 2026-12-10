# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T22:07:30.409412+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0449` n `13`; crypto_alt avg `0.1306` n `240`; crypto_major avg `0.2641` n `8`; equity avg `0.1761` n `169`; fx avg `0.0194` n `6`; index avg `0.0256` n `27`; metal avg `0.0398` n `21`; unknown avg `128.5534` n `1250`
- 1h: commodity avg `-0.0926` n `13`; crypto_alt avg `-0.1124` n `240`; crypto_major avg `-0.0099` n `8`; equity avg `-0.3499` n `169`; fx avg `-0.0214` n `6`; index avg `-0.0187` n `27`; metal avg `-0.0938` n `21`; unknown avg `0.295` n `1240`
- 4h: commodity avg `-0.1744` n `13`; crypto_alt avg `-0.7047` n `240`; crypto_major avg `-0.6963` n `8`; equity avg `-1.2653` n `169`; fx avg `-0.0914` n `6`; index avg `-0.1251` n `27`; metal avg `-0.3465` n `21`; unknown avg `2.3281` n `1172`
- 24h: commodity avg `0.0292` n `13`; crypto_alt avg `-1.3446` n `240`; crypto_major avg `-3.1985` n `8`; equity avg `-4.7318` n `169`; fx avg `-0.1539` n `6`; index avg `-0.5506` n `27`; metal avg `-1.4385` n `21`; unknown avg `557.8875` n `1052`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1764`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1508`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1354`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1074`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0911`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
