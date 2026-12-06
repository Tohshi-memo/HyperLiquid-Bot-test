# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T11:22:31.229191+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.8769` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0068` n `13`; crypto_alt avg `-0.2117` n `240`; crypto_major avg `-0.5413` n `8`; equity avg `-0.0901` n `169`; fx avg `-0.0078` n `6`; index avg `-0.0039` n `27`; metal avg `-0.0057` n `21`; unknown avg `0.3522` n `1269`
- 1h: commodity avg `-0.0186` n `13`; crypto_alt avg `0.1487` n `240`; crypto_major avg `-0.0871` n `8`; equity avg `0.2609` n `169`; fx avg `-0.027` n `6`; index avg `0.0312` n `27`; metal avg `0.0058` n `21`; unknown avg `-0.0285` n `1255`
- 4h: commodity avg `0.0016` n `13`; crypto_alt avg `1.8877` n `240`; crypto_major avg `1.92` n `8`; equity avg `0.5751` n `169`; fx avg `-0.0319` n `6`; index avg `0.0513` n `27`; metal avg `0.0431` n `21`; unknown avg `270.6064` n `1161`
- 24h: commodity avg `0.0358` n `13`; crypto_alt avg `3.2738` n `240`; crypto_major avg `3.2706` n `8`; equity avg `0.8247` n `169`; fx avg `0.0455` n `6`; index avg `-0.0269` n `27`; metal avg `0.0407` n `21`; unknown avg `230.2581` n `1075`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.136`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0999`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0975`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
