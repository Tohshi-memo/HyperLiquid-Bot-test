# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T07:07:26.043765+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.36` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0042` n `13`; crypto_alt avg `0.1138` n `240`; crypto_major avg `0.2504` n `8`; equity avg `0.1316` n `169`; fx avg `0.0066` n `6`; index avg `0.0166` n `27`; metal avg `0.0041` n `21`; unknown avg `-0.0318` n `1258`
- 1h: commodity avg `-0.0712` n `13`; crypto_alt avg `-0.104` n `240`; crypto_major avg `0.1681` n `8`; equity avg `0.0246` n `169`; fx avg `0.0124` n `6`; index avg `-0.0013` n `27`; metal avg `0.0109` n `21`; unknown avg `-0.0161` n `1252`
- 4h: commodity avg `-0.0225` n `13`; crypto_alt avg `-0.0148` n `240`; crypto_major avg `0.7489` n `8`; equity avg `0.0015` n `169`; fx avg `0.031` n `6`; index avg `-0.0107` n `27`; metal avg `-0.0725` n `21`; unknown avg `0.6285` n `1218`
- 24h: commodity avg `0.0926` n `13`; crypto_alt avg `-1.7527` n `240`; crypto_major avg `-0.5196` n `8`; equity avg `-2.3422` n `169`; fx avg `0.0613` n `6`; index avg `-0.16` n `27`; metal avg `-0.3921` n `21`; unknown avg `1.2993` n `1080`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1322`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1284`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0999`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0936`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
