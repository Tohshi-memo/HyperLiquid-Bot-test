# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T03:22:27.530763+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.008` n `13`; crypto_alt avg `-0.1413` n `240`; crypto_major avg `-0.1728` n `8`; equity avg `-0.1805` n `168`; fx avg `0.0202` n `6`; index avg `-0.0198` n `27`; metal avg `0.0091` n `21`; unknown avg `157.9512` n `1264`
- 1h: commodity avg `0.005` n `13`; crypto_alt avg `-0.1437` n `240`; crypto_major avg `-0.1118` n `8`; equity avg `-0.8682` n `168`; fx avg `0.0205` n `6`; index avg `-0.0856` n `27`; metal avg `-0.003` n `21`; unknown avg `0.8611` n `1260`
- 4h: commodity avg `0.1502` n `13`; crypto_alt avg `-0.3413` n `240`; crypto_major avg `-0.1475` n `8`; equity avg `-0.9859` n `168`; fx avg `-0.0248` n `6`; index avg `-0.0353` n `27`; metal avg `-0.2659` n `21`; unknown avg `131.4298` n `1250`
- 24h: commodity avg `1.1473` n `13`; crypto_alt avg `-1.614` n `240`; crypto_major avg `-1.5178` n `8`; equity avg `-0.2903` n `168`; fx avg `0.0698` n `6`; index avg `0.0052` n `27`; metal avg `-0.1601` n `21`; unknown avg `181.7986` n `1104`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0516`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0463`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0443`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0438`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0427`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0416`, n `668`, weak_sample_signal
