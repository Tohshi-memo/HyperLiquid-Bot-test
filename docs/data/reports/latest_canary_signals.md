# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T20:23:13.281520+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0447` n `13`; crypto_alt avg `-0.0198` n `240`; crypto_major avg `-0.0806` n `8`; equity avg `0.0999` n `188`; fx avg `-0.0033` n `6`; index avg `0.0083` n `27`; metal avg `-0.0178` n `21`; unknown avg `0.0382` n `1292`
- 1h: commodity avg `0.0909` n `13`; crypto_alt avg `0.0166` n `240`; crypto_major avg `-0.1105` n `8`; equity avg `0.1741` n `188`; fx avg `0.0047` n `6`; index avg `0.0158` n `27`; metal avg `-0.0569` n `21`; unknown avg `0.0089` n `1266`
- 4h: commodity avg `0.2117` n `13`; crypto_alt avg `-0.1553` n `240`; crypto_major avg `-0.7649` n `8`; equity avg `0.3955` n `188`; fx avg `-0.0136` n `6`; index avg `0.048` n `27`; metal avg `-0.0614` n `21`; unknown avg `0.0952` n `1254`
- 24h: commodity avg `0.2578` n `13`; crypto_alt avg `-4.0753` n `240`; crypto_major avg `-3.991` n `8`; equity avg `-0.0493` n `187`; fx avg `-0.1303` n `6`; index avg `0.0002` n `27`; metal avg `-0.279` n `21`; unknown avg `-0.8256` n `858`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1297`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.096`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0767`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
