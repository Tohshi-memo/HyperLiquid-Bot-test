# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T20:52:26.717336+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0109` n `13`; crypto_alt avg `-0.0609` n `240`; crypto_major avg `0.0056` n `8`; equity avg `-0.0212` n `169`; fx avg `-0.0089` n `6`; index avg `-0.007` n `27`; metal avg `-0.0017` n `21`; unknown avg `20.5297` n `1275`
- 1h: commodity avg `0.0107` n `13`; crypto_alt avg `0.0992` n `240`; crypto_major avg `0.1534` n `8`; equity avg `-0.0205` n `169`; fx avg `-0.003` n `6`; index avg `-0.002` n `27`; metal avg `-0.0152` n `21`; unknown avg `1.7721` n `1249`
- 4h: commodity avg `0.0079` n `13`; crypto_alt avg `0.5013` n `240`; crypto_major avg `0.736` n `8`; equity avg `0.1417` n `169`; fx avg `0.0093` n `6`; index avg `0.035` n `27`; metal avg `0.0042` n `21`; unknown avg `2.4998` n `1205`
- 24h: commodity avg `0.0546` n `13`; crypto_alt avg `0.3844` n `240`; crypto_major avg `1.0359` n `8`; equity avg `0.1715` n `169`; fx avg `0.0042` n `6`; index avg `0.0297` n `27`; metal avg `0.0203` n `21`; unknown avg `1.4071` n `1090`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1449`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1446`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1265`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1131`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1031`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1014`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0924`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
