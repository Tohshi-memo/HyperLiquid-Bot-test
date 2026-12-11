# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T03:52:26.422214+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0017` n `13`; crypto_alt avg `-0.1184` n `240`; crypto_major avg `-0.2694` n `8`; equity avg `-0.2153` n `169`; fx avg `0.0028` n `6`; index avg `-0.0546` n `27`; metal avg `-0.0671` n `21`; unknown avg `-0.2199` n `1272`
- 1h: commodity avg `-0.029` n `13`; crypto_alt avg `-0.0157` n `240`; crypto_major avg `-0.0883` n `8`; equity avg `0.4755` n `169`; fx avg `-0.041` n `6`; index avg `0.0272` n `27`; metal avg `0.0267` n `21`; unknown avg `1.564` n `1252`
- 4h: commodity avg `-0.2661` n `13`; crypto_alt avg `-0.3718` n `240`; crypto_major avg `-0.4058` n `8`; equity avg `-0.2306` n `169`; fx avg `0.044` n `6`; index avg `-0.0954` n `27`; metal avg `-0.269` n `21`; unknown avg `45.8336` n `1236`
- 24h: commodity avg `-0.1081` n `13`; crypto_alt avg `-2.4079` n `240`; crypto_major avg `-3.4302` n `8`; equity avg `-4.2345` n `169`; fx avg `-0.1267` n `6`; index avg `-0.5783` n `27`; metal avg `-1.3119` n `21`; unknown avg `580.0459` n `1006`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1902`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.16`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.14`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1258`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.076`, n `668`, weak_sample_signal
