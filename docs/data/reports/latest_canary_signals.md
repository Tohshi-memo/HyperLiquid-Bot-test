# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T11:52:29.608434+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0692` n `13`; crypto_alt avg `0.0755` n `240`; crypto_major avg `0.054` n `8`; equity avg `-0.1961` n `169`; fx avg `-0.0046` n `6`; index avg `-0.024` n `27`; metal avg `-0.0877` n `21`; unknown avg `0.1239` n `1272`
- 1h: commodity avg `0.1291` n `13`; crypto_alt avg `0.3237` n `240`; crypto_major avg `0.5845` n `8`; equity avg `0.2785` n `169`; fx avg `-0.0111` n `6`; index avg `0.0182` n `27`; metal avg `0.043` n `21`; unknown avg `0.7261` n `1260`
- 4h: commodity avg `0.1376` n `13`; crypto_alt avg `-0.9561` n `240`; crypto_major avg `-0.6845` n `8`; equity avg `0.1352` n `169`; fx avg `-0.0018` n `6`; index avg `0.008` n `27`; metal avg `0.0425` n `21`; unknown avg `67.2919` n `1218`
- 24h: commodity avg `-0.1285` n `13`; crypto_alt avg `1.1695` n `240`; crypto_major avg `0.2687` n `8`; equity avg `2.4501` n `169`; fx avg `-0.0172` n `6`; index avg `0.1292` n `27`; metal avg `-0.0118` n `21`; unknown avg `82.3807` n `1072`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1443`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1036`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0929`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0896`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.076`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0757`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.062`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0568`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0511`, n `668`, weak_sample_signal
