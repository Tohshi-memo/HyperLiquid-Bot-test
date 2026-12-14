# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T00:52:26.494405+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0528` n `13`; crypto_alt avg `-0.0792` n `240`; crypto_major avg `-0.0232` n `8`; equity avg `0.0649` n `169`; fx avg `-0.0389` n `6`; index avg `0.0167` n `27`; metal avg `-0.0065` n `21`; unknown avg `0.4125` n `1277`
- 1h: commodity avg `0.1247` n `13`; crypto_alt avg `0.2183` n `240`; crypto_major avg `0.1824` n `8`; equity avg `0.0863` n `169`; fx avg `-0.0749` n `6`; index avg `0.0331` n `27`; metal avg `0.0066` n `21`; unknown avg `0.7666` n `1247`
- 4h: commodity avg `0.1106` n `13`; crypto_alt avg `-0.359` n `240`; crypto_major avg `-0.2811` n `8`; equity avg `-0.0744` n `169`; fx avg `-0.0523` n `6`; index avg `0.0275` n `27`; metal avg `0.0251` n `21`; unknown avg `-0.3679` n `1185`
- 24h: commodity avg `0.1581` n `13`; crypto_alt avg `-0.4251` n `240`; crypto_major avg `0.6841` n `8`; equity avg `0.1455` n `169`; fx avg `-0.0547` n `6`; index avg `0.0633` n `27`; metal avg `0.0635` n `21`; unknown avg `-0.4671` n `1044`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1486`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.144`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1338`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1101`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1071`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0987`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0979`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0937`, n `668`, weak_sample_signal
