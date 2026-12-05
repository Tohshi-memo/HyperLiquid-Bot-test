# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T06:07:25.874399+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.2713` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.2016` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `0.0287` n `13`; crypto_alt avg `0.1969` n `240`; crypto_major avg `0.2607` n `8`; equity avg `0.0506` n `169`; fx avg `0.0314` n `6`; index avg `0.0065` n `27`; metal avg `-0.0082` n `21`; unknown avg `-0.069` n `1235`
- 1h: commodity avg `0.02` n `13`; crypto_alt avg `-0.4974` n `240`; crypto_major avg `-0.4236` n `8`; equity avg `-0.0355` n `169`; fx avg `0.0176` n `6`; index avg `-0.0013` n `27`; metal avg `-0.0098` n `21`; unknown avg `-0.2163` n `1238`
- 4h: commodity avg `0.0586` n `13`; crypto_alt avg `3.1819` n `240`; crypto_major avg `2.2602` n `8`; equity avg `0.8796` n `169`; fx avg `0.0178` n `6`; index avg `0.0784` n `27`; metal avg `-0.0111` n `21`; unknown avg `1.9919` n `1226`
- 24h: commodity avg `-0.7408` n `13`; crypto_alt avg `-10.4286` n `240`; crypto_major avg `-10.5321` n `8`; equity avg `-1.0931` n `169`; fx avg `0.0514` n `6`; index avg `-0.1135` n `27`; metal avg `1.1041` n `21`; unknown avg `-1.1289` n `1013`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1107`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0989`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.09`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0846`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0729`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
