# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T04:37:28.854930+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.59` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0006` n `13`; crypto_alt avg `-0.0303` n `240`; crypto_major avg `-0.0706` n `8`; equity avg `0.0262` n `206`; fx avg `-0.0074` n `6`; index avg `-0.0001` n `27`; metal avg `-0.0025` n `21`; unknown avg `1.5404` n `1404`
- 1h: commodity avg `0.0001` n `13`; crypto_alt avg `0.1529` n `240`; crypto_major avg `0.0816` n `8`; equity avg `-0.1173` n `206`; fx avg `-0.0344` n `6`; index avg `-0.0337` n `27`; metal avg `0.0645` n `21`; unknown avg `2.4483` n `1360`
- 4h: commodity avg `0.2378` n `13`; crypto_alt avg `0.9182` n `240`; crypto_major avg `0.2494` n `8`; equity avg `0.1743` n `206`; fx avg `-0.0544` n `6`; index avg `-0.004` n `27`; metal avg `0.2014` n `21`; unknown avg `2.3071` n `1356`
- 24h: commodity avg `-0.3372` n `13`; crypto_alt avg `1.1099` n `240`; crypto_major avg `0.8095` n `8`; equity avg `0.5972` n `206`; fx avg `-0.0218` n `6`; index avg `0.0988` n `27`; metal avg `0.1952` n `21`; unknown avg `4.5228` n `940`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1107`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.105`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1008`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1003`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0917`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0844`, n `668`, weak_sample_signal
