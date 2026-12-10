# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T06:52:27.847053+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0042` n `13`; crypto_alt avg `0.1312` n `240`; crypto_major avg `0.2823` n `8`; equity avg `0.2413` n `169`; fx avg `-0.0056` n `6`; index avg `0.029` n `27`; metal avg `0.0528` n `21`; unknown avg `-0.0013` n `1278`
- 1h: commodity avg `-0.0892` n `13`; crypto_alt avg `0.3005` n `240`; crypto_major avg `0.3425` n `8`; equity avg `0.0874` n `169`; fx avg `-0.0043` n `6`; index avg `0.0232` n `27`; metal avg `-0.016` n `21`; unknown avg `0.9328` n `1236`
- 4h: commodity avg `-0.0262` n `13`; crypto_alt avg `0.9522` n `240`; crypto_major avg `0.2988` n `8`; equity avg `-0.0563` n `169`; fx avg `0.0061` n `6`; index avg `0.0217` n `27`; metal avg `0.0617` n `21`; unknown avg `1.4868` n `1222`
- 24h: commodity avg `-0.2617` n `13`; crypto_alt avg `2.3902` n `240`; crypto_major avg `2.8152` n `8`; equity avg `2.4957` n `169`; fx avg `0.066` n `6`; index avg `0.1707` n `27`; metal avg `0.1661` n `21`; unknown avg `398.6142` n `1012`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1416`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0682`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0586`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0567`, n `668`, weak_sample_signal
