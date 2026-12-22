# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T21:37:29.236272+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `5.1755` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `4.9708` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `3.867` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_commodity_crypto_divergence: score `2.2434` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 1h_crypto_metal_divergence: score `2.1683` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `1.5709` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0204` n `13`; crypto_alt avg `-0.0856` n `240`; crypto_major avg `-0.2463` n `8`; equity avg `0.0322` n `188`; fx avg `-0.0007` n `6`; index avg `0.0014` n `27`; metal avg `-0.0149` n `21`; unknown avg `15.3038` n `1356`
- 1h: commodity avg `-0.0407` n `13`; crypto_alt avg `1.453` n `240`; crypto_major avg `2.2027` n `8`; equity avg `0.6318` n `188`; fx avg `-0.0066` n `6`; index avg `0.0412` n `27`; metal avg `0.0344` n `21`; unknown avg `11.2458` n `1206`
- 4h: commodity avg `-0.0659` n `13`; crypto_alt avg `3.5719` n `240`; crypto_major avg `5.1096` n `8`; equity avg `1.2426` n `188`; fx avg `0.0052` n `6`; index avg `0.1163` n `27`; metal avg `0.1388` n `21`; unknown avg `9.815` n `1194`
- 24h: commodity avg `0.6845` n `13`; crypto_alt avg `2.0969` n `240`; crypto_major avg `4.6561` n `8`; equity avg `-2.1386` n `188`; fx avg `0.0687` n `6`; index avg `-0.1877` n `27`; metal avg `-0.1967` n `21`; unknown avg `3.9341` n `1014`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1326`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1244`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1168`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0729`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0722`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0712`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0673`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.067`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
