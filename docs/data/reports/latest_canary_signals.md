# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T20:37:56.436915+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.0` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `1.6776` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0204` n `13`; crypto_alt avg `-0.0592` n `240`; crypto_major avg `-0.1589` n `8`; equity avg `0.0439` n `169`; fx avg `-0.0016` n `6`; index avg `0.0069` n `27`; metal avg `0.0187` n `21`; unknown avg `0.6396` n `1275`
- 1h: commodity avg `-0.0636` n `13`; crypto_alt avg `0.0566` n `240`; crypto_major avg `0.0122` n `8`; equity avg `0.2622` n `169`; fx avg `0.011` n `6`; index avg `0.0315` n `27`; metal avg `-0.0193` n `21`; unknown avg `1.7074` n `1245`
- 4h: commodity avg `0.0474` n `13`; crypto_alt avg `0.531` n `240`; crypto_major avg `1.7178` n `8`; equity avg `1.3959` n `169`; fx avg `0.011` n `6`; index avg `0.1295` n `27`; metal avg `0.0402` n `21`; unknown avg `66.9292` n `1246`
- 24h: commodity avg `0.2234` n `13`; crypto_alt avg `1.0287` n `240`; crypto_major avg `0.5054` n `8`; equity avg `5.1787` n `169`; fx avg `0.1401` n `6`; index avg `0.1962` n `27`; metal avg `-0.1683` n `21`; unknown avg `67.0893` n `1136`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1379`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1342`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1105`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0907`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
