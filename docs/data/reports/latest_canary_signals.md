# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T23:53:02.258786+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0028` n `13`; crypto_alt avg `0.6925` n `240`; crypto_major avg `0.551` n `8`; equity avg `0.1313` n `169`; fx avg `0.0036` n `6`; index avg `-0.0509` n `27`; metal avg `0.0074` n `21`; unknown avg `0.1272` n `1271`
- 1h: commodity avg `-0.0142` n `13`; crypto_alt avg `0.213` n `240`; crypto_major avg `-0.2046` n `8`; equity avg `-0.1693` n `169`; fx avg `0.0071` n `6`; index avg `-0.1068` n `27`; metal avg `-0.018` n `21`; unknown avg `-0.2748` n `1241`
- 4h: commodity avg `0.0357` n `13`; crypto_alt avg `1.9629` n `240`; crypto_major avg `0.8385` n `8`; equity avg `0.0614` n `169`; fx avg `0.0497` n `6`; index avg `-0.097` n `27`; metal avg `-0.0049` n `21`; unknown avg `2.0837` n `1183`
- 24h: commodity avg `-0.0444` n `13`; crypto_alt avg `0.9484` n `240`; crypto_major avg `-2.7462` n `8`; equity avg `0.3125` n `169`; fx avg `0.087` n `6`; index avg `-0.062` n `27`; metal avg `0.0465` n `21`; unknown avg `249.0345` n `1048`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1196`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1081`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0898`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.079`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0763`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
