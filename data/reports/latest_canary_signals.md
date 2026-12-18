# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T14:07:28.513659+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1187` n `13`; crypto_alt avg `-0.1763` n `240`; crypto_major avg `-0.0629` n `8`; equity avg `0.135` n `170`; fx avg `-0.0049` n `6`; index avg `0.0073` n `27`; metal avg `-0.1064` n `21`; unknown avg `-0.0987` n `1261`
- 1h: commodity avg `0.2421` n `13`; crypto_alt avg `-0.4512` n `240`; crypto_major avg `-0.7662` n `8`; equity avg `-0.2348` n `170`; fx avg `0.0052` n `6`; index avg `-0.0115` n `27`; metal avg `-0.0798` n `21`; unknown avg `0.054` n `1261`
- 4h: commodity avg `0.2536` n `13`; crypto_alt avg `-0.3279` n `240`; crypto_major avg `-0.3744` n `8`; equity avg `-0.0919` n `170`; fx avg `-0.038` n `6`; index avg `-0.0095` n `27`; metal avg `-0.0252` n `21`; unknown avg `-0.4893` n `1249`
- 24h: commodity avg `0.0085` n `13`; crypto_alt avg `-0.3302` n `240`; crypto_major avg `-1.9413` n `8`; equity avg `0.9875` n `170`; fx avg `0.0873` n `6`; index avg `0.2017` n `27`; metal avg `-0.3139` n `21`; unknown avg `280.4163` n `1110`

## Correlations

- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1707`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1321`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.127`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0956`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
