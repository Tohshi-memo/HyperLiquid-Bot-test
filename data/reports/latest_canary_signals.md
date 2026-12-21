# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T18:07:41.402046+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0385` n `13`; crypto_alt avg `-0.0581` n `240`; crypto_major avg `-0.2041` n `8`; equity avg `-0.0469` n `188`; fx avg `0.0013` n `6`; index avg `0.0007` n `27`; metal avg `-0.0308` n `21`; unknown avg `0.2679` n `1268`
- 1h: commodity avg `-0.0057` n `13`; crypto_alt avg `-0.2466` n `240`; crypto_major avg `-0.5482` n `8`; equity avg `0.1371` n `188`; fx avg `-0.0106` n `6`; index avg `0.018` n `27`; metal avg `-0.0382` n `21`; unknown avg `1.0856` n `1270`
- 4h: commodity avg `-0.0469` n `13`; crypto_alt avg `-0.5624` n `240`; crypto_major avg `-0.4081` n `8`; equity avg `-0.5592` n `187`; fx avg `-0.0603` n `6`; index avg `-0.0527` n `27`; metal avg `-0.0682` n `21`; unknown avg `-0.6525` n `1252`
- 24h: commodity avg `0.1257` n `13`; crypto_alt avg `-3.6408` n `240`; crypto_major avg `-3.2337` n `8`; equity avg `0.0309` n `187`; fx avg `-0.1312` n `6`; index avg `-0.0188` n `27`; metal avg `-0.2467` n `21`; unknown avg `-0.4515` n `860`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1301`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0698`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0681`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0661`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0589`, n `668`, weak_sample_signal
