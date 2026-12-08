# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T18:07:29.690847+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.01` - Polymarket crypto volume is unusually high.
- 1h_crypto_metal_divergence: score `2.0059` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0133` n `13`; crypto_alt avg `0.6037` n `240`; crypto_major avg `0.9609` n `8`; equity avg `-0.026` n `169`; fx avg `0.0042` n `6`; index avg `0.002` n `27`; metal avg `-0.0182` n `21`; unknown avg `1.5987` n `1253`
- 1h: commodity avg `0.0307` n `13`; crypto_alt avg `1.1757` n `240`; crypto_major avg `2.019` n `8`; equity avg `0.704` n `169`; fx avg `-0.0028` n `6`; index avg `0.0541` n `27`; metal avg `0.0131` n `21`; unknown avg `5.8117` n `1256`
- 4h: commodity avg `-0.0609` n `13`; crypto_alt avg `-0.4213` n `240`; crypto_major avg `0.3303` n `8`; equity avg `-0.1754` n `169`; fx avg `0.0531` n `6`; index avg `-0.0002` n `27`; metal avg `-0.0605` n `21`; unknown avg `0.537` n `1240`
- 24h: commodity avg `0.0014` n `13`; crypto_alt avg `1.3753` n `240`; crypto_major avg `0.0425` n `8`; equity avg `4.54` n `169`; fx avg `0.1341` n `6`; index avg `0.1408` n `27`; metal avg `0.0047` n `21`; unknown avg `288.0111` n `1132`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1384`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1308`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1052`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
