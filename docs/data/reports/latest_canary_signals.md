# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T16:07:33.782265+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1613` n `13`; crypto_alt avg `-0.0432` n `240`; crypto_major avg `-0.1152` n `8`; equity avg `-0.0989` n `206`; fx avg `-0.0267` n `6`; index avg `-0.0049` n `27`; metal avg `-0.0` n `21`; unknown avg `8.8334` n `1364`
- 1h: commodity avg `-0.2534` n `13`; crypto_alt avg `-0.0539` n `240`; crypto_major avg `-0.1138` n `8`; equity avg `-0.3467` n `206`; fx avg `-0.0402` n `6`; index avg `-0.0304` n `27`; metal avg `-0.1276` n `21`; unknown avg `0.6023` n `1366`
- 4h: commodity avg `-0.0585` n `13`; crypto_alt avg `-0.3165` n `240`; crypto_major avg `-0.1424` n `8`; equity avg `-0.1516` n `206`; fx avg `-0.0632` n `6`; index avg `-0.0282` n `27`; metal avg `-0.3977` n `21`; unknown avg `1.206` n `1364`
- 24h: commodity avg `-0.0073` n `13`; crypto_alt avg `0.9111` n `240`; crypto_major avg `-0.5567` n `8`; equity avg `0.7025` n `206`; fx avg `-0.0967` n `6`; index avg `0.0444` n `27`; metal avg `-0.0299` n `21`; unknown avg `1.7662` n `1126`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1343`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1308`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1287`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1169`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1137`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
