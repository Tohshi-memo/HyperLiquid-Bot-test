# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T13:07:45.151012+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.3602` n `13`; crypto_alt avg `-0.0224` n `240`; crypto_major avg `-0.1275` n `8`; equity avg `-0.2856` n `188`; fx avg `-0.0013` n `6`; index avg `-0.0351` n `27`; metal avg `-0.0217` n `21`; unknown avg `0.3291` n `1342`
- 1h: commodity avg `0.41` n `13`; crypto_alt avg `-0.3364` n `240`; crypto_major avg `-0.381` n `8`; equity avg `-0.5414` n `188`; fx avg `-0.0223` n `6`; index avg `-0.066` n `27`; metal avg `-0.14` n `21`; unknown avg `0.3914` n `1346`
- 4h: commodity avg `0.5414` n `13`; crypto_alt avg `-0.8028` n `240`; crypto_major avg `-0.537` n `8`; equity avg `-0.8371` n `188`; fx avg `-0.019` n `6`; index avg `-0.1049` n `27`; metal avg `-0.2534` n `21`; unknown avg `0.0713` n `1226`
- 24h: commodity avg `1.1843` n `13`; crypto_alt avg `-1.5291` n `240`; crypto_major avg `-0.8034` n `8`; equity avg `-3.1989` n `187`; fx avg `0.0466` n `6`; index avg `-0.3724` n `27`; metal avg `-0.5693` n `21`; unknown avg `1.071` n `994`

## Correlations

- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1101`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1004`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0759`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0714`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0641`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0617`, n `668`, weak_sample_signal
