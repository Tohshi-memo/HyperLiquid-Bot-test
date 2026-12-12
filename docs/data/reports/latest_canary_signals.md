# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T01:07:26.610177+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.008` n `13`; crypto_alt avg `0.1812` n `240`; crypto_major avg `0.2999` n `8`; equity avg `0.1593` n `169`; fx avg `0.001` n `6`; index avg `0.0191` n `27`; metal avg `0.0042` n `21`; unknown avg `-0.1376` n `1263`
- 1h: commodity avg `-0.0304` n `13`; crypto_alt avg `-0.3173` n `240`; crypto_major avg `0.1026` n `8`; equity avg `0.2439` n `169`; fx avg `0.0039` n `6`; index avg `0.0181` n `27`; metal avg `0.0439` n `21`; unknown avg `-0.2785` n `1253`
- 4h: commodity avg `-0.0862` n `13`; crypto_alt avg `0.5167` n `240`; crypto_major avg `1.1692` n `8`; equity avg `0.3817` n `169`; fx avg `-0.0158` n `6`; index avg `0.0309` n `27`; metal avg `0.1103` n `21`; unknown avg `0.7029` n `1187`
- 24h: commodity avg `-1.2223` n `13`; crypto_alt avg `0.4827` n `240`; crypto_major avg `-0.2172` n `8`; equity avg `1.9076` n `169`; fx avg `-0.0954` n `6`; index avg `0.1984` n `27`; metal avg `0.4743` n `21`; unknown avg `215.4349` n `956`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1736`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1164`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1104`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1094`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0985`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0927`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0897`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
