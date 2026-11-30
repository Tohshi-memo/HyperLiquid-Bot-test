# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T02:37:32.435684+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.6294` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0269` n `13`; crypto_alt avg `0.3904` n `239`; crypto_major avg `0.4302` n `8`; equity avg `0.015` n `168`; fx avg `-0.0213` n `6`; index avg `0.0047` n `27`; metal avg `-0.0558` n `21`; unknown avg `0.3018` n `1261`
- 1h: commodity avg `0.1141` n `13`; crypto_alt avg `0.4552` n `239`; crypto_major avg `1.0591` n `8`; equity avg `0.0932` n `168`; fx avg `-0.1023` n `6`; index avg `0.0217` n `27`; metal avg `-0.0845` n `21`; unknown avg `0.2125` n `1247`
- 4h: commodity avg `0.0171` n `13`; crypto_alt avg `1.1413` n `239`; crypto_major avg `1.6991` n `8`; equity avg `0.4525` n `168`; fx avg `-0.082` n `6`; index avg `0.0838` n `27`; metal avg `0.0697` n `21`; unknown avg `846.7353` n `1191`
- 24h: commodity avg `-0.0761` n `13`; crypto_alt avg `0.8215` n `239`; crypto_major avg `1.9517` n `8`; equity avg `1.2317` n `168`; fx avg `-0.0372` n `6`; index avg `0.1954` n `27`; metal avg `0.0081` n `20`; unknown avg `184.2901` n `972`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1545`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1542`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1285`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1242`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0674`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0655`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0639`, n `668`, weak_sample_signal
