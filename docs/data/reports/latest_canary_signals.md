# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T20:22:29.717181+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.01` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `1.9244` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0232` n `13`; crypto_alt avg `-0.1171` n `240`; crypto_major avg `-0.0653` n `8`; equity avg `0.0266` n `169`; fx avg `0.0092` n `6`; index avg `-0.0063` n `27`; metal avg `-0.0096` n `21`; unknown avg `0.5611` n `1263`
- 1h: commodity avg `-0.0753` n `13`; crypto_alt avg `-0.1228` n `240`; crypto_major avg `0.0426` n `8`; equity avg `-0.0731` n `169`; fx avg `0.0202` n `6`; index avg `-0.011` n `27`; metal avg `-0.0405` n `21`; unknown avg `0.9952` n `1243`
- 4h: commodity avg `0.0316` n `13`; crypto_alt avg `0.5831` n `240`; crypto_major avg `1.9167` n `8`; equity avg `1.3045` n `169`; fx avg `0.0046` n `6`; index avg `0.1141` n `27`; metal avg `-0.0077` n `21`; unknown avg `63.0309` n `1248`
- 24h: commodity avg `0.1744` n `13`; crypto_alt avg `0.9592` n `240`; crypto_major avg `0.5245` n `8`; equity avg `5.0497` n `169`; fx avg `0.1407` n `6`; index avg `0.1858` n `27`; metal avg `-0.1528` n `21`; unknown avg `67.3216` n `1136`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1379`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1322`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0989`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
