# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T03:07:41.461940+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0148` n `13`; crypto_alt avg `0.1031` n `240`; crypto_major avg `0.0897` n `8`; equity avg `0.037` n `169`; fx avg `0.0039` n `6`; index avg `0.003` n `27`; metal avg `0.0071` n `21`; unknown avg `0.0029` n `1261`
- 1h: commodity avg `-0.0605` n `13`; crypto_alt avg `0.1098` n `240`; crypto_major avg `-0.2044` n `8`; equity avg `0.0331` n `169`; fx avg `0.0034` n `6`; index avg `0.0` n `27`; metal avg `0.0044` n `21`; unknown avg `-0.0033` n `1261`
- 4h: commodity avg `-0.074` n `13`; crypto_alt avg `0.1045` n `240`; crypto_major avg `0.5502` n `8`; equity avg `0.1018` n `169`; fx avg `0.0145` n `6`; index avg `-0.0068` n `27`; metal avg `0.0145` n `21`; unknown avg `1.6057` n `1251`
- 24h: commodity avg `-1.1235` n `13`; crypto_alt avg `1.1883` n `240`; crypto_major avg `0.5144` n `8`; equity avg `2.2399` n `169`; fx avg `-0.1305` n `6`; index avg `0.2748` n `27`; metal avg `0.7335` n `21`; unknown avg `6.8688` n `954`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1731`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1154`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.113`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1094`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0971`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0925`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
