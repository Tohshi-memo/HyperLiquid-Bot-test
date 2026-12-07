# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T01:52:25.255368+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0254` n `13`; crypto_alt avg `-0.2956` n `240`; crypto_major avg `-0.2248` n `8`; equity avg `-0.2422` n `169`; fx avg `-0.0004` n `6`; index avg `-0.0331` n `27`; metal avg `-0.084` n `21`; unknown avg `34.5541` n `1271`
- 1h: commodity avg `0.1813` n `13`; crypto_alt avg `-0.2135` n `240`; crypto_major avg `-0.6631` n `8`; equity avg `-0.3456` n `169`; fx avg `-0.017` n `6`; index avg `0.0025` n `27`; metal avg `-0.3179` n `21`; unknown avg `34.5218` n `1247`
- 4h: commodity avg `0.0255` n `13`; crypto_alt avg `-0.4198` n `240`; crypto_major avg `-1.0562` n `8`; equity avg `-1.1071` n `169`; fx avg `-0.0623` n `6`; index avg `-0.1354` n `27`; metal avg `-0.1567` n `21`; unknown avg `1.9136` n `1199`
- 24h: commodity avg `0.105` n `13`; crypto_alt avg `3.6627` n `240`; crypto_major avg `4.9145` n `8`; equity avg `0.4026` n `169`; fx avg `-0.0671` n `6`; index avg `0.06` n `27`; metal avg `-0.0059` n `21`; unknown avg `62.5051` n `1025`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1682`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1398`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1298`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.099`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0961`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0755`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.074`, n `668`, weak_sample_signal
