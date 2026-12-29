# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T13:37:34.835576+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0311` n `13`; crypto_alt avg `0.0123` n `240`; crypto_major avg `0.0284` n `8`; equity avg `-0.0562` n `206`; fx avg `0.0034` n `6`; index avg `-0.0088` n `27`; metal avg `-0.0297` n `21`; unknown avg `1.9353` n `1412`
- 1h: commodity avg `-0.0606` n `13`; crypto_alt avg `0.0483` n `240`; crypto_major avg `-0.064` n `8`; equity avg `0.1549` n `206`; fx avg `-0.0141` n `6`; index avg `0.004` n `27`; metal avg `-0.09` n `21`; unknown avg `1.2074` n `1386`
- 4h: commodity avg `-0.3221` n `13`; crypto_alt avg `-0.0913` n `240`; crypto_major avg `-0.8109` n `8`; equity avg `-0.1505` n `206`; fx avg `-0.0089` n `6`; index avg `-0.013` n `27`; metal avg `-0.3031` n `21`; unknown avg `2.6789` n `1365`
- 24h: commodity avg `-0.5948` n `13`; crypto_alt avg `1.0805` n `240`; crypto_major avg `-0.9483` n `8`; equity avg `1.1472` n `206`; fx avg `-0.1112` n `6`; index avg `0.0974` n `27`; metal avg `0.3186` n `21`; unknown avg `36.6864` n `1106`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1332`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1291`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1045`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
