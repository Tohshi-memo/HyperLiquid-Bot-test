# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T20:12:48.782722+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0566` n `13`; crypto_alt avg `-0.2631` n `240`; crypto_major avg `-0.1119` n `8`; equity avg `-0.2635` n `169`; fx avg `0.0007` n `6`; index avg `-0.0394` n `27`; metal avg `-0.0059` n `21`; unknown avg `1.8878` n `1245`
- 1h: commodity avg `-0.1616` n `13`; crypto_alt avg `-0.4482` n `240`; crypto_major avg `-0.3555` n `8`; equity avg `-0.4266` n `169`; fx avg `-0.0015` n `6`; index avg `-0.0554` n `27`; metal avg `-0.0735` n `21`; unknown avg `0.9002` n `1245`
- 4h: commodity avg `-0.1624` n `13`; crypto_alt avg `-0.066` n `240`; crypto_major avg `0.1402` n `8`; equity avg `-0.2423` n `169`; fx avg `-0.0149` n `6`; index avg `-0.0024` n `27`; metal avg `0.2393` n `21`; unknown avg `1.5288` n `1247`
- 24h: commodity avg `-1.4208` n `13`; crypto_alt avg `-1.0611` n `240`; crypto_major avg `-2.5469` n `8`; equity avg `-0.3345` n `169`; fx avg `-0.0186` n `6`; index avg `0.0075` n `27`; metal avg `0.0354` n `21`; unknown avg `4.6787` n `998`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1819`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.123`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1188`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1092`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1077`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1068`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
