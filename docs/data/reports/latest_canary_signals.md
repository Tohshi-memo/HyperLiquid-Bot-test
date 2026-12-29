# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T07:22:51.386943+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.41` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0578` n `13`; crypto_alt avg `-0.0351` n `240`; crypto_major avg `-0.0843` n `8`; equity avg `0.0392` n `206`; fx avg `-0.0157` n `6`; index avg `0.0018` n `27`; metal avg `-0.0233` n `21`; unknown avg `0.1941` n `1408`
- 1h: commodity avg `0.0768` n `13`; crypto_alt avg `-0.0002` n `240`; crypto_major avg `-0.2908` n `8`; equity avg `0.047` n `206`; fx avg `-0.0169` n `6`; index avg `-0.0064` n `27`; metal avg `-0.0045` n `21`; unknown avg `0.848` n `1380`
- 4h: commodity avg `0.0481` n `13`; crypto_alt avg `-0.1812` n `240`; crypto_major avg `-0.4073` n `8`; equity avg `0.0346` n `206`; fx avg `-0.0689` n `6`; index avg `0.0064` n `27`; metal avg `0.1762` n `21`; unknown avg `0.9413` n `1332`
- 24h: commodity avg `-0.1956` n `13`; crypto_alt avg `1.6465` n `240`; crypto_major avg `1.414` n `8`; equity avg `2.0004` n `206`; fx avg `-0.1018` n `6`; index avg `0.2016` n `27`; metal avg `0.39` n `21`; unknown avg `7.531` n `928`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1432`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1264`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1258`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1246`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1207`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
