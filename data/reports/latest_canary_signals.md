# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T12:37:28.903106+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0264` n `13`; crypto_alt avg `0.0888` n `240`; crypto_major avg `-0.1017` n `8`; equity avg `-0.1016` n `169`; fx avg `0.002` n `6`; index avg `-0.0016` n `27`; metal avg `0.0809` n `21`; unknown avg `0.1889` n `1281`
- 1h: commodity avg `-0.1828` n `13`; crypto_alt avg `-0.2576` n `240`; crypto_major avg `-0.0458` n `8`; equity avg `-0.1979` n `169`; fx avg `-0.023` n `6`; index avg `-0.0209` n `27`; metal avg `0.1247` n `21`; unknown avg `0.1008` n `1249`
- 4h: commodity avg `-0.1593` n `13`; crypto_alt avg `-0.3158` n `240`; crypto_major avg `-0.107` n `8`; equity avg `-0.3816` n `169`; fx avg `-0.0254` n `6`; index avg `-0.0439` n `27`; metal avg `0.1912` n `21`; unknown avg `347.0633` n `1157`
- 24h: commodity avg `0.0581` n `13`; crypto_alt avg `-0.5556` n `240`; crypto_major avg `-0.7459` n `8`; equity avg `-0.907` n `169`; fx avg `-0.0448` n `6`; index avg `-0.0729` n `27`; metal avg `-0.4009` n `21`; unknown avg `0.523` n `1017`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1646`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1143`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.112`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1076`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
