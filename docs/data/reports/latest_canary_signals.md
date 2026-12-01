# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T20:22:31.595115+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.026` n `13`; crypto_alt avg `0.0221` n `240`; crypto_major avg `0.1292` n `8`; equity avg `-0.0385` n `168`; fx avg `0.0068` n `6`; index avg `0.004` n `27`; metal avg `-0.0154` n `21`; unknown avg `-0.0457` n `1264`
- 1h: commodity avg `-0.028` n `13`; crypto_alt avg `-0.2284` n `240`; crypto_major avg `-0.2067` n `8`; equity avg `-0.1669` n `168`; fx avg `0.0048` n `6`; index avg `0.0085` n `27`; metal avg `0.0171` n `21`; unknown avg `2.4636` n `1252`
- 4h: commodity avg `-0.1869` n `13`; crypto_alt avg `-0.4401` n `240`; crypto_major avg `0.0034` n `8`; equity avg `0.4969` n `168`; fx avg `0.0518` n `6`; index avg `0.0486` n `27`; metal avg `0.0928` n `21`; unknown avg `18.9372` n `1234`
- 24h: commodity avg `1.202` n `13`; crypto_alt avg `3.52` n `240`; crypto_major avg `3.7786` n `8`; equity avg `3.129` n `168`; fx avg `0.0924` n `6`; index avg `0.2424` n `27`; metal avg `0.0886` n `21`; unknown avg `44.7615` n `1086`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0854`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0798`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0667`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0535`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0535`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.05`, n `668`, weak_sample_signal
