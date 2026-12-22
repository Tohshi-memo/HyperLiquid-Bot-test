# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T04:52:37.082140+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0196` n `13`; crypto_alt avg `0.0127` n `240`; crypto_major avg `-0.0001` n `8`; equity avg `0.0937` n `188`; fx avg `-0.0047` n `6`; index avg `-0.0079` n `27`; metal avg `-0.0005` n `21`; unknown avg `5.9925` n `1294`
- 1h: commodity avg `-0.0447` n `13`; crypto_alt avg `-0.2844` n `240`; crypto_major avg `-0.3679` n `8`; equity avg `-0.455` n `188`; fx avg `-0.0062` n `6`; index avg `-0.0586` n `27`; metal avg `-0.1278` n `21`; unknown avg `4.6798` n `1254`
- 4h: commodity avg `-0.1063` n `13`; crypto_alt avg `0.3447` n `240`; crypto_major avg `0.4849` n `8`; equity avg `-0.8083` n `188`; fx avg `0.0128` n `6`; index avg `-0.0783` n `27`; metal avg `-0.2243` n `21`; unknown avg `2.2016` n `1248`
- 24h: commodity avg `0.1145` n `13`; crypto_alt avg `-2.1965` n `240`; crypto_major avg `-1.0874` n `8`; equity avg `-1.7096` n `187`; fx avg `0.0571` n `6`; index avg `-0.1635` n `27`; metal avg `-0.6563` n `21`; unknown avg `0.7921` n `800`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1032`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0787`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0752`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0564`, n `668`, weak_sample_signal
