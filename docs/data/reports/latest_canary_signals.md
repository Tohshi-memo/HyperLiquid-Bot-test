# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T13:37:24.503207+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `78.0` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0079` n `13`; crypto_alt avg `0.2057` n `240`; crypto_major avg `0.1865` n `8`; equity avg `0.0149` n `169`; fx avg `0.0157` n `6`; index avg `0.0049` n `27`; metal avg `0.0074` n `21`; unknown avg `0.6354` n `1279`
- 1h: commodity avg `-0.0065` n `13`; crypto_alt avg `0.2142` n `240`; crypto_major avg `0.1604` n `8`; equity avg `0.0723` n `169`; fx avg `-0.0125` n `6`; index avg `0.0112` n `27`; metal avg `0.0039` n `21`; unknown avg `0.0799` n `1267`
- 4h: commodity avg `0.0012` n `13`; crypto_alt avg `-0.1302` n `240`; crypto_major avg `-0.5549` n `8`; equity avg `-0.2505` n `169`; fx avg `0.0092` n `6`; index avg `-0.0129` n `27`; metal avg `0.0134` n `21`; unknown avg `112.9601` n `1222`
- 24h: commodity avg `0.0444` n `13`; crypto_alt avg `1.0051` n `240`; crypto_major avg `0.3227` n `8`; equity avg `0.2084` n `169`; fx avg `0.0148` n `6`; index avg `0.0289` n `27`; metal avg `0.0572` n `21`; unknown avg `3.6864` n `1107`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1637`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1488`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1415`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0891`, n `668`, weak_sample_signal
