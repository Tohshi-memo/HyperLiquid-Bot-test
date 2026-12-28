# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T12:22:30.535837+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.5` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0048` n `13`; crypto_alt avg `-0.1435` n `240`; crypto_major avg `-0.0996` n `8`; equity avg `-0.1219` n `206`; fx avg `-0.0034` n `6`; index avg `0.001` n `27`; metal avg `-0.0545` n `21`; unknown avg `3.0689` n `1376`
- 1h: commodity avg `-0.0495` n `13`; crypto_alt avg `-0.2787` n `240`; crypto_major avg `-0.3786` n `8`; equity avg `-0.3806` n `206`; fx avg `-0.0048` n `6`; index avg `-0.0226` n `27`; metal avg `-0.0409` n `21`; unknown avg `-0.2896` n `1322`
- 4h: commodity avg `0.1118` n `13`; crypto_alt avg `0.3965` n `240`; crypto_major avg `0.0971` n `8`; equity avg `-0.0071` n `206`; fx avg `0.0065` n `6`; index avg `-0.007` n `27`; metal avg `-0.0468` n `21`; unknown avg `4.1683` n `1266`
- 24h: commodity avg `-0.3287` n `13`; crypto_alt avg `-3.4656` n `240`; crypto_major avg `-2.8844` n `8`; equity avg `-2.369` n `206`; fx avg `0.0843` n `6`; index avg `-0.1745` n `27`; metal avg `-0.4457` n `21`; unknown avg `4.4227` n `993`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1277`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1146`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1057`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.097`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0689`, n `668`, weak_sample_signal
