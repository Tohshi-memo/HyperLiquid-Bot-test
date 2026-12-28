# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T10:52:30.812587+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.14` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0155` n `13`; crypto_alt avg `0.114` n `240`; crypto_major avg `0.0249` n `8`; equity avg `0.1253` n `206`; fx avg `-0.0137` n `6`; index avg `0.0111` n `27`; metal avg `0.0194` n `21`; unknown avg `-0.049` n `1374`
- 1h: commodity avg `-0.0535` n `13`; crypto_alt avg `-0.0051` n `240`; crypto_major avg `-0.2601` n `8`; equity avg `0.139` n `206`; fx avg `-0.0204` n `6`; index avg `-0.0223` n `27`; metal avg `-0.0276` n `21`; unknown avg `0.1957` n `1350`
- 4h: commodity avg `0.0478` n `13`; crypto_alt avg `-0.7945` n `240`; crypto_major avg `-0.7482` n `8`; equity avg `-0.482` n `206`; fx avg `0.0575` n `6`; index avg `-0.0341` n `27`; metal avg `-0.1706` n `21`; unknown avg `2.8401` n `1208`
- 24h: commodity avg `-0.3234` n `13`; crypto_alt avg `-3.663` n `240`; crypto_major avg `-2.9175` n `8`; equity avg `-2.1327` n `206`; fx avg `0.1022` n `6`; index avg `-0.1686` n `27`; metal avg `-0.3947` n `21`; unknown avg `5.0335` n `1053`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1286`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1074`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1038`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1027`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.099`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0972`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0766`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal
