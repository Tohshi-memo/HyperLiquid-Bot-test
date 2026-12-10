# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T12:37:40.833274+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0597` n `13`; crypto_alt avg `-0.0315` n `240`; crypto_major avg `0.1617` n `8`; equity avg `-0.0142` n `169`; fx avg `-0.0011` n `6`; index avg `-0.0026` n `27`; metal avg `-0.0136` n `21`; unknown avg `-0.266` n `1270`
- 1h: commodity avg `0.3079` n `13`; crypto_alt avg `0.2434` n `240`; crypto_major avg `0.2536` n `8`; equity avg `-0.3035` n `169`; fx avg `-0.0029` n `6`; index avg `-0.025` n `27`; metal avg `-0.062` n `21`; unknown avg `0.8513` n `1246`
- 4h: commodity avg `0.4115` n `13`; crypto_alt avg `-0.3961` n `240`; crypto_major avg `0.3148` n `8`; equity avg `0.5243` n `169`; fx avg `0.0389` n `6`; index avg `0.0709` n `27`; metal avg `0.1759` n `21`; unknown avg `0.247` n `1244`
- 24h: commodity avg `0.1525` n `13`; crypto_alt avg `0.991` n `240`; crypto_major avg `-0.4059` n `8`; equity avg `1.7491` n `169`; fx avg `-0.0354` n `6`; index avg `0.0804` n `27`; metal avg `0.0243` n `21`; unknown avg `80.1` n `1068`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1471`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0544`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0538`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0535`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0526`, n `668`, weak_sample_signal
