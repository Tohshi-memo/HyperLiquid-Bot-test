# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T03:37:33.551750+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0481` n `13`; crypto_alt avg `0.094` n `240`; crypto_major avg `0.0943` n `8`; equity avg `-0.0895` n `188`; fx avg `0.0189` n `6`; index avg `0.0006` n `27`; metal avg `-0.0383` n `21`; unknown avg `-0.0846` n `1286`
- 1h: commodity avg `-0.0285` n `13`; crypto_alt avg `0.3531` n `240`; crypto_major avg `0.34` n `8`; equity avg `-0.2168` n `188`; fx avg `0.0109` n `6`; index avg `0.0018` n `27`; metal avg `-0.0515` n `21`; unknown avg `0.0791` n `1264`
- 4h: commodity avg `-0.0751` n `13`; crypto_alt avg `0.5375` n `240`; crypto_major avg `0.8083` n `8`; equity avg `-0.5451` n `188`; fx avg `0.035` n `6`; index avg `-0.0601` n `27`; metal avg `-0.0722` n `21`; unknown avg `1.6042` n `1256`
- 24h: commodity avg `0.2018` n `13`; crypto_alt avg `-1.758` n `240`; crypto_major avg `-0.6219` n `8`; equity avg `-0.856` n `187`; fx avg `0.0042` n `6`; index avg `-0.0493` n `27`; metal avg `-0.2876` n `21`; unknown avg `0.3461` n `814`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0747`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0605`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0562`, n `668`, weak_sample_signal
