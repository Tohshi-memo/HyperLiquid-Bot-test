# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T13:52:57.819297+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_commodity_crypto_divergence: score `2.3552` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `2.3451` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0445` n `13`; crypto_alt avg `0.7367` n `240`; crypto_major avg `1.1714` n `8`; equity avg `0.3125` n `168`; fx avg `-0.0005` n `6`; index avg `0.0253` n `27`; metal avg `-0.079` n `21`; unknown avg `4.5024` n `1268`
- 1h: commodity avg `-0.0635` n `13`; crypto_alt avg `2.0473` n `240`; crypto_major avg `2.2917` n `8`; equity avg `1.0209` n `168`; fx avg `-0.018` n `6`; index avg `0.0963` n `27`; metal avg `-0.0534` n `21`; unknown avg `1.1315` n `1255`
- 4h: commodity avg `-0.1295` n `13`; crypto_alt avg `1.4427` n `240`; crypto_major avg `-0.0334` n `8`; equity avg `-0.087` n `168`; fx avg `0.0003` n `6`; index avg `0.0052` n `27`; metal avg `0.2444` n `21`; unknown avg `271.8798` n `1117`
- 24h: commodity avg `-0.4913` n `13`; crypto_alt avg `-4.7705` n `240`; crypto_major avg `-8.2016` n `8`; equity avg `0.8833` n `168`; fx avg `-0.2738` n `6`; index avg `0.0377` n `27`; metal avg `0.4764` n `21`; unknown avg `265.9754` n `999`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0966`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0707`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0671`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0657`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0588`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.055`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0492`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0478`, n `668`, weak_sample_signal
