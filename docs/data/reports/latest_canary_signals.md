# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T20:07:35.598260+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `5.49` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.1331` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0225` n `13`; crypto_alt avg `0.7513` n `240`; crypto_major avg `1.103` n `8`; equity avg `0.6568` n `169`; fx avg `-0.0082` n `6`; index avg `0.0655` n `27`; metal avg `0.2219` n `21`; unknown avg `12.726` n `1234`
- 1h: commodity avg `-0.0134` n `13`; crypto_alt avg `1.2545` n `240`; crypto_major avg `1.4906` n `8`; equity avg `0.8159` n `169`; fx avg `0.0596` n `6`; index avg `0.1022` n `27`; metal avg `0.5672` n `21`; unknown avg `7.3475` n `1236`
- 4h: commodity avg `-0.0142` n `13`; crypto_alt avg `-1.1511` n `240`; crypto_major avg `-1.1781` n `8`; equity avg `-0.3558` n `169`; fx avg `-0.0127` n `6`; index avg `-0.045` n `27`; metal avg `0.0379` n `21`; unknown avg `77.9092` n `1244`
- 24h: commodity avg `-0.1982` n `13`; crypto_alt avg `-0.2732` n `240`; crypto_major avg `2.6667` n `8`; equity avg `1.6704` n `169`; fx avg `0.0936` n `6`; index avg `0.0777` n `27`; metal avg `0.3238` n `21`; unknown avg `1.4556` n `1067`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1337`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1108`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0716`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0639`, n `668`, weak_sample_signal
