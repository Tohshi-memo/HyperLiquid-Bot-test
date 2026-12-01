# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T15:37:30.810871+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0201` n `13`; crypto_alt avg `0.4347` n `240`; crypto_major avg `0.2693` n `8`; equity avg `0.7157` n `168`; fx avg `0.0265` n `6`; index avg `0.0686` n `27`; metal avg `0.0695` n `21`; unknown avg `4.6782` n `1264`
- 1h: commodity avg `0.0461` n `13`; crypto_alt avg `0.7386` n `240`; crypto_major avg `0.4305` n `8`; equity avg `1.5489` n `168`; fx avg `-0.0303` n `6`; index avg `0.0848` n `27`; metal avg `-0.0547` n `21`; unknown avg `2.6219` n `1262`
- 4h: commodity avg `1.0078` n `13`; crypto_alt avg `-0.1703` n `240`; crypto_major avg `-0.7191` n `8`; equity avg `0.1898` n `168`; fx avg `-0.0916` n `6`; index avg `-0.0277` n `27`; metal avg `-0.4138` n `21`; unknown avg `3.1348` n `1250`
- 24h: commodity avg `0.8291` n `13`; crypto_alt avg `3.6884` n `240`; crypto_major avg `3.3408` n `8`; equity avg `3.1404` n `168`; fx avg `0.038` n `6`; index avg `0.2168` n `27`; metal avg `0.0314` n `21`; unknown avg `45.7892` n `1118`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0747`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0711`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0648`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0583`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0488`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0481`, n `668`, weak_sample_signal
