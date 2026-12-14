# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T04:22:49.431576+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0172` n `13`; crypto_alt avg `-0.1626` n `240`; crypto_major avg `-0.2592` n `8`; equity avg `-0.2055` n `169`; fx avg `0.0175` n `6`; index avg `-0.0311` n `27`; metal avg `-0.0572` n `21`; unknown avg `-0.1571` n `1267`
- 1h: commodity avg `0.0388` n `13`; crypto_alt avg `0.0144` n `240`; crypto_major avg `-0.167` n `8`; equity avg `-0.0808` n `169`; fx avg `0.0337` n `6`; index avg `-0.0033` n `27`; metal avg `-0.1025` n `21`; unknown avg `0.0732` n `1249`
- 4h: commodity avg `0.11` n `13`; crypto_alt avg `0.3328` n `240`; crypto_major avg `-0.8141` n `8`; equity avg `-0.4721` n `169`; fx avg `-0.0273` n `6`; index avg `-0.0198` n `27`; metal avg `-0.4396` n `21`; unknown avg `3.3812` n `1241`
- 24h: commodity avg `0.2207` n `13`; crypto_alt avg `0.2408` n `240`; crypto_major avg `-0.3514` n `8`; equity avg `-0.5656` n `169`; fx avg `-0.0248` n `6`; index avg `0.0018` n `27`; metal avg `-0.3351` n `21`; unknown avg `0.4824` n `1034`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1591`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1392`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1228`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1099`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1081`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1049`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0987`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
