# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T17:53:07.104236+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0524` n `13`; crypto_alt avg `0.0104` n `240`; crypto_major avg `0.2114` n `8`; equity avg `0.119` n `188`; fx avg `0.0018` n `6`; index avg `0.02` n `27`; metal avg `0.0036` n `21`; unknown avg `0.1554` n `1366`
- 1h: commodity avg `0.0055` n `13`; crypto_alt avg `-0.4429` n `240`; crypto_major avg `-0.38` n `8`; equity avg `-0.4012` n `188`; fx avg `0.0084` n `6`; index avg `-0.0363` n `27`; metal avg `-0.105` n `21`; unknown avg `-0.0611` n `1350`
- 4h: commodity avg `-0.1427` n `13`; crypto_alt avg `-0.435` n `240`; crypto_major avg `-0.2112` n `8`; equity avg `-0.531` n `188`; fx avg `-0.0376` n `6`; index avg `0.0067` n `27`; metal avg `0.064` n `21`; unknown avg `121.2474` n `1336`
- 24h: commodity avg `0.8214` n `13`; crypto_alt avg `-1.3516` n `240`; crypto_major avg `-0.6678` n `8`; equity avg `-3.074` n `188`; fx avg `0.0736` n `6`; index avg `-0.2291` n `27`; metal avg `-0.3526` n `21`; unknown avg `0.7921` n `994`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1314`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1256`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1232`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0697`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0665`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
