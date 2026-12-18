# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T14:22:33.985596+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0268` n `13`; crypto_alt avg `0.1795` n `240`; crypto_major avg `0.3305` n `8`; equity avg `0.2308` n `170`; fx avg `-0.0193` n `6`; index avg `0.0292` n `27`; metal avg `0.0497` n `21`; unknown avg `0.63` n `1281`
- 1h: commodity avg `0.2564` n `13`; crypto_alt avg `-0.0911` n `240`; crypto_major avg `-0.1042` n `8`; equity avg `0.1678` n `170`; fx avg `-0.03` n `6`; index avg `0.0253` n `27`; metal avg `-0.0589` n `21`; unknown avg `0.0913` n `1261`
- 4h: commodity avg `0.2687` n `13`; crypto_alt avg `-0.1554` n `240`; crypto_major avg `-0.0018` n `8`; equity avg `0.1457` n `170`; fx avg `-0.0568` n `6`; index avg `0.0199` n `27`; metal avg `0.0261` n `21`; unknown avg `-0.501` n `1249`
- 24h: commodity avg `0.1315` n `13`; crypto_alt avg `-0.0814` n `240`; crypto_major avg `-1.4102` n `8`; equity avg `1.1888` n `170`; fx avg `0.0855` n `6`; index avg `0.2284` n `27`; metal avg `-0.2894` n `21`; unknown avg `280.4437` n `1110`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1772`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1377`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1268`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0992`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
