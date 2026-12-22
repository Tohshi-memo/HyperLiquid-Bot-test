# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T18:52:33.320794+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0882` n `13`; crypto_alt avg `0.0439` n `240`; crypto_major avg `0.0172` n `8`; equity avg `0.2448` n `188`; fx avg `-0.0022` n `6`; index avg `0.0282` n `27`; metal avg `0.022` n `21`; unknown avg `2.3898` n `1366`
- 1h: commodity avg `-0.0614` n `13`; crypto_alt avg `0.3114` n `240`; crypto_major avg `0.3654` n `8`; equity avg `0.5541` n `188`; fx avg `0.0071` n `6`; index avg `0.0633` n `27`; metal avg `0.0415` n `21`; unknown avg `0.733` n `1346`
- 4h: commodity avg `-0.0685` n `13`; crypto_alt avg `-0.498` n `240`; crypto_major avg `-0.2173` n `8`; equity avg `0.0563` n `188`; fx avg `-0.022` n `6`; index avg `0.046` n `27`; metal avg `-0.1352` n `21`; unknown avg `0.4562` n `1328`
- 24h: commodity avg `0.7876` n `13`; crypto_alt avg `-1.1012` n `240`; crypto_major avg `-0.0982` n `8`; equity avg `-2.5438` n `188`; fx avg `0.0714` n `6`; index avg `-0.1801` n `27`; metal avg `-0.3263` n `21`; unknown avg `-0.0247` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1278`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1223`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1194`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0743`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0651`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0651`, n `668`, weak_sample_signal
