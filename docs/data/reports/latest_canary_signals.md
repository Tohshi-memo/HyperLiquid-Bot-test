# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T02:22:24.205217+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.04` n `13`; crypto_alt avg `0.0185` n `239`; crypto_major avg `0.4114` n `8`; equity avg `0.0666` n `168`; fx avg `-0.0022` n `6`; index avg `0.0171` n `27`; metal avg `0.0121` n `21`; unknown avg `0.2609` n `1263`
- 1h: commodity avg `0.1974` n `13`; crypto_alt avg `-0.5117` n `239`; crypto_major avg `-0.2623` n `8`; equity avg `-0.8159` n `168`; fx avg `-0.0475` n `6`; index avg `-0.0456` n `27`; metal avg `-0.1439` n `21`; unknown avg `1.93` n `1255`
- 4h: commodity avg `0.0376` n `13`; crypto_alt avg `0.5554` n `239`; crypto_major avg `1.1286` n `8`; equity avg `0.3698` n `168`; fx avg `-0.0568` n `6`; index avg `0.0761` n `27`; metal avg `0.1068` n `21`; unknown avg `918.4105` n `1187`
- 24h: commodity avg `-0.0457` n `13`; crypto_alt avg `0.2275` n `239`; crypto_major avg `1.3307` n `8`; equity avg `1.1458` n `168`; fx avg `-0.0159` n `6`; index avg `0.1874` n `27`; metal avg `0.0321` n `20`; unknown avg `183.7552` n `978`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1593`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1559`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1345`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1265`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0976`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0657`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0619`, n `668`, weak_sample_signal
