# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T00:52:32.611618+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0046` n `13`; crypto_alt avg `0.1201` n `240`; crypto_major avg `0.0676` n `8`; equity avg `-0.053` n `188`; fx avg `-0.015` n `6`; index avg `-0.0189` n `27`; metal avg `-0.0196` n `21`; unknown avg `0.5399` n `1296`
- 1h: commodity avg `-0.0021` n `13`; crypto_alt avg `-0.2726` n `240`; crypto_major avg `-0.1974` n `8`; equity avg `-0.3235` n `188`; fx avg `0.0157` n `6`; index avg `-0.0458` n `27`; metal avg `-0.0654` n `21`; unknown avg `-0.2978` n `1266`
- 4h: commodity avg `0.0388` n `13`; crypto_alt avg `0.2525` n `240`; crypto_major avg `1.0179` n `8`; equity avg `0.1854` n `188`; fx avg `0.0203` n `6`; index avg `-0.007` n `27`; metal avg `0.0418` n `21`; unknown avg `292.252` n `1080`
- 24h: commodity avg `0.428` n `13`; crypto_alt avg `-2.3279` n `240`; crypto_major avg `-1.7027` n `8`; equity avg `0.2671` n `187`; fx avg `-0.0262` n `6`; index avg `0.0263` n `27`; metal avg `-0.496` n `21`; unknown avg `0.5128` n `818`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0895`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0695`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0624`, n `668`, weak_sample_signal
