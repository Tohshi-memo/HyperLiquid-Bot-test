# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T05:52:29.775059+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `2.3753` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `2.3483` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `-0.0322` n `13`; crypto_alt avg `-0.8435` n `240`; crypto_major avg `-0.7614` n `8`; equity avg `-0.0489` n `169`; fx avg `-0.0112` n `6`; index avg `-0.0028` n `27`; metal avg `-0.0034` n `21`; unknown avg `8.2403` n `1270`
- 1h: commodity avg `0.0216` n `13`; crypto_alt avg `-0.1838` n `240`; crypto_major avg `0.0235` n `8`; equity avg `-0.0021` n `169`; fx avg `-0.0103` n `6`; index avg `-0.0013` n `27`; metal avg `-0.0046` n `21`; unknown avg `12.0113` n `1256`
- 4h: commodity avg `0.0629` n `13`; crypto_alt avg `3.332` n `240`; crypto_major avg `2.4112` n `8`; equity avg `0.9773` n `169`; fx avg `-0.0154` n `6`; index avg `0.0929` n `27`; metal avg `0.0359` n `21`; unknown avg `10.0228` n `1244`
- 24h: commodity avg `-0.7468` n `13`; crypto_alt avg `-10.7511` n `240`; crypto_major avg `-11.0214` n `8`; equity avg `-0.738` n `169`; fx avg `0.0312` n `6`; index avg `-0.0831` n `27`; metal avg `1.1528` n `21`; unknown avg `-1.0695` n `1013`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1108`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0984`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0843`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0721`, n `668`, weak_sample_signal
