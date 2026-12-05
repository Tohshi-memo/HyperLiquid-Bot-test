# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T16:37:22.557303+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.08` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `-1.6477` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.623` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.022` n `13`; crypto_alt avg `0.155` n `240`; crypto_major avg `0.0171` n `8`; equity avg `-0.013` n `169`; fx avg `-0.0004` n `6`; index avg `-0.0013` n `27`; metal avg `-0.0137` n `21`; unknown avg `0.9999` n `1271`
- 1h: commodity avg `-0.0429` n `13`; crypto_alt avg `-0.3917` n `240`; crypto_major avg `-0.6215` n `8`; equity avg `-0.2277` n `169`; fx avg `0.0049` n `6`; index avg `-0.0224` n `27`; metal avg `-0.0078` n `21`; unknown avg `201.4804` n `1237`
- 4h: commodity avg `-0.0553` n `13`; crypto_alt avg `-1.4675` n `240`; crypto_major avg `-1.645` n `8`; equity avg `-0.28` n `169`; fx avg `0.0225` n `6`; index avg `-0.022` n `27`; metal avg `0.0027` n `21`; unknown avg `9.7482` n `1233`
- 24h: commodity avg `-0.2721` n `13`; crypto_alt avg `-12.4681` n `240`; crypto_major avg `-13.622` n `8`; equity avg `-2.4654` n `169`; fx avg `-0.0276` n `6`; index avg `-0.2531` n `27`; metal avg `0.0477` n `21`; unknown avg `192.2234` n `1071`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1143`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1046`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0998`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0949`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0934`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
