# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T09:52:34.043043+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0131` n `13`; crypto_alt avg `-0.1233` n `240`; crypto_major avg `-0.0142` n `8`; equity avg `0.0271` n `188`; fx avg `-0.0047` n `6`; index avg `0.0028` n `27`; metal avg `-0.01` n `21`; unknown avg `-0.2321` n `1372`
- 1h: commodity avg `-0.1806` n `13`; crypto_alt avg `0.0403` n `240`; crypto_major avg `-0.1613` n `8`; equity avg `0.0734` n `188`; fx avg `0.0074` n `6`; index avg `0.0005` n `27`; metal avg `0.0427` n `21`; unknown avg `0.1269` n `1356`
- 4h: commodity avg `-0.5196` n `13`; crypto_alt avg `0.6807` n `240`; crypto_major avg `0.4132` n `8`; equity avg `0.5518` n `188`; fx avg `0.0277` n `6`; index avg `0.0578` n `27`; metal avg `0.2503` n `21`; unknown avg `2.4529` n `1278`
- 24h: commodity avg `-0.477` n `13`; crypto_alt avg `1.3319` n `240`; crypto_major avg `2.5323` n `8`; equity avg `-0.1972` n `188`; fx avg `-0.0126` n `6`; index avg `0.0567` n `27`; metal avg `0.1951` n `21`; unknown avg `3.4456` n `1024`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1749`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1066`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0832`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0805`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0766`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0724`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0595`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0529`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0498`, n `668`, weak_sample_signal
