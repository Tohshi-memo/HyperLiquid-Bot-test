# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T23:52:28.001558+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-4.5879` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.006` n `13`; crypto_alt avg `-0.1454` n `240`; crypto_major avg `-0.3345` n `8`; equity avg `-0.2183` n `169`; fx avg `0.0002` n `6`; index avg `-0.0297` n `27`; metal avg `-0.022` n `21`; unknown avg `0.7212` n `1270`
- 1h: commodity avg `-0.0533` n `13`; crypto_alt avg `-0.2915` n `240`; crypto_major avg `-0.6574` n `8`; equity avg `-0.6595` n `169`; fx avg `-0.0021` n `6`; index avg `-0.0696` n `27`; metal avg `-0.0212` n `21`; unknown avg `0.4973` n `1248`
- 4h: commodity avg `-0.1454` n `13`; crypto_alt avg `-0.2757` n `240`; crypto_major avg `-0.6163` n `8`; equity avg `3.9716` n `169`; fx avg `-0.0118` n `6`; index avg `-0.0318` n `27`; metal avg `0.1101` n `21`; unknown avg `9.6024` n `1194`
- 24h: commodity avg `-0.8625` n `13`; crypto_alt avg `0.5101` n `240`; crypto_major avg `-0.9692` n `8`; equity avg `-0.9534` n `169`; fx avg `-0.0193` n `6`; index avg `-0.3659` n `27`; metal avg `-0.4997` n `21`; unknown avg `16.5825` n `1001`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1644`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1286`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.127`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.1047`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1042`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1021`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0938`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0876`, n `668`, weak_sample_signal
