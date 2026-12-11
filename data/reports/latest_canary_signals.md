# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T22:22:33.183020+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0525` n `13`; crypto_alt avg `-0.0722` n `240`; crypto_major avg `0.0808` n `8`; equity avg `-0.0172` n `169`; fx avg `0.0046` n `6`; index avg `-0.0037` n `27`; metal avg `-0.008` n `21`; unknown avg `0.0018` n `1277`
- 1h: commodity avg `-0.0315` n `13`; crypto_alt avg `-0.2085` n `240`; crypto_major avg `0.1305` n `8`; equity avg `0.0382` n `169`; fx avg `-0.0117` n `6`; index avg `-0.0003` n `27`; metal avg `0.0447` n `21`; unknown avg `0.3275` n `1231`
- 4h: commodity avg `-0.3212` n `13`; crypto_alt avg `-0.3506` n `240`; crypto_major avg `0.3248` n `8`; equity avg `-0.1644` n `169`; fx avg `0.0015` n `6`; index avg `-0.0394` n `27`; metal avg `0.0933` n `21`; unknown avg `1.4634` n `1173`
- 24h: commodity avg `-1.3714` n `13`; crypto_alt avg `-0.1645` n `240`; crypto_major avg `-1.3351` n `8`; equity avg `0.8707` n `169`; fx avg `-0.0429` n `6`; index avg `0.0925` n `27`; metal avg `0.295` n `21`; unknown avg `5.4279` n `962`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.176`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1201`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1138`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1127`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1015`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
