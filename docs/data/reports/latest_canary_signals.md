# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T02:22:27.563389+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.89` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.002` n `13`; crypto_alt avg `-0.2396` n `240`; crypto_major avg `-0.4482` n `8`; equity avg `-0.2618` n `169`; fx avg `0.0153` n `6`; index avg `-0.0286` n `27`; metal avg `0.0382` n `21`; unknown avg `0.3269` n `1274`
- 1h: commodity avg `0.0485` n `13`; crypto_alt avg `-0.117` n `240`; crypto_major avg `-0.1339` n `8`; equity avg `0.1464` n `169`; fx avg `0.0204` n `6`; index avg `0.0264` n `27`; metal avg `0.0574` n `21`; unknown avg `3.893` n `1264`
- 4h: commodity avg `-0.041` n `13`; crypto_alt avg `-0.3753` n `240`; crypto_major avg `-0.2815` n `8`; equity avg `-0.4633` n `169`; fx avg `0.0239` n `6`; index avg `-0.0355` n `27`; metal avg `-0.0566` n `21`; unknown avg `3.6467` n `1196`
- 24h: commodity avg `0.3149` n `13`; crypto_alt avg `-0.1854` n `240`; crypto_major avg `0.2124` n `8`; equity avg `-0.6214` n `169`; fx avg `0.1514` n `6`; index avg `0.037` n `27`; metal avg `-0.4091` n `21`; unknown avg `-0.2222` n `1080`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1642`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1209`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1184`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0967`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
