# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T17:37:30.792082+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.008` n `13`; crypto_alt avg `0.1242` n `240`; crypto_major avg `0.0857` n `8`; equity avg `-0.0394` n `206`; fx avg `0.0013` n `6`; index avg `-0.0043` n `27`; metal avg `-0.0104` n `21`; unknown avg `0.7824` n `1511`
- 1h: commodity avg `0.0441` n `13`; crypto_alt avg `-0.2595` n `240`; crypto_major avg `-0.1991` n `8`; equity avg `0.0175` n `206`; fx avg `-0.0068` n `6`; index avg `0.003` n `27`; metal avg `-0.0564` n `21`; unknown avg `0.4078` n `1477`
- 4h: commodity avg `-0.2555` n `13`; crypto_alt avg `-0.6632` n `240`; crypto_major avg `-0.5755` n `8`; equity avg `-1.2019` n `206`; fx avg `-0.0007` n `6`; index avg `-0.1471` n `27`; metal avg `-0.1719` n `21`; unknown avg `9.6007` n `1446`
- 24h: commodity avg `-0.8877` n `13`; crypto_alt avg `1.368` n `240`; crypto_major avg `-0.231` n `8`; equity avg `-1.0799` n `206`; fx avg `-0.0975` n `6`; index avg `-0.094` n `27`; metal avg `-0.3791` n `21`; unknown avg `1.0183` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1752`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1623`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1309`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1227`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.119`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1028`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
