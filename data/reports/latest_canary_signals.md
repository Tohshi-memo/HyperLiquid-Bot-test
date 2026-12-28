# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T06:07:35.588419+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.65` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0084` n `13`; crypto_alt avg `0.0812` n `240`; crypto_major avg `0.0872` n `8`; equity avg `-0.0367` n `206`; fx avg `-0.0091` n `6`; index avg `0.0074` n `27`; metal avg `0.066` n `21`; unknown avg `41.6553` n `1340`
- 1h: commodity avg `-0.0142` n `13`; crypto_alt avg `-0.0204` n `240`; crypto_major avg `0.0527` n `8`; equity avg `-0.3795` n `206`; fx avg `0.0078` n `6`; index avg `-0.0133` n `27`; metal avg `-0.01` n `21`; unknown avg `4.4626` n `1330`
- 4h: commodity avg `0.1175` n `13`; crypto_alt avg `-0.555` n `240`; crypto_major avg `-0.4948` n `8`; equity avg `-0.6479` n `206`; fx avg `-0.0054` n `6`; index avg `-0.0144` n `27`; metal avg `0.0468` n `21`; unknown avg `4.1842` n `1285`
- 24h: commodity avg `-0.3782` n `13`; crypto_alt avg `-2.151` n `240`; crypto_major avg `-1.4171` n `8`; equity avg `-1.5428` n `206`; fx avg `0.032` n `6`; index avg `-0.1134` n `27`; metal avg `-0.2225` n `21`; unknown avg `414.5403` n `1095`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1349`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1301`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1096`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1064`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0884`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0852`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
