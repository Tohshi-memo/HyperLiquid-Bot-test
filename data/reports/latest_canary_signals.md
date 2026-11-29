# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T03:22:21.820718+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0024` n `13`; crypto_alt avg `0.0595` n `239`; crypto_major avg `-0.0592` n `8`; equity avg `0.0111` n `168`; fx avg `0.001` n `6`; index avg `0.0038` n `27`; metal avg `-0.0008` n `20`; unknown avg `-0.1418` n `1264`
- 1h: commodity avg `-0.0091` n `13`; crypto_alt avg `0.1031` n `239`; crypto_major avg `0.023` n `8`; equity avg `0.1346` n `168`; fx avg `0.0092` n `6`; index avg `0.0174` n `27`; metal avg `-0.0145` n `20`; unknown avg `0.234` n `1254`
- 4h: commodity avg `-0.071` n `13`; crypto_alt avg `-0.1666` n `239`; crypto_major avg `-0.2678` n `8`; equity avg `0.3253` n `168`; fx avg `-0.0007` n `6`; index avg `0.0375` n `27`; metal avg `0.0229` n `20`; unknown avg `233.1778` n `1250`
- 24h: commodity avg `0.0715` n `13`; crypto_alt avg `-2.9387` n `239`; crypto_major avg `-1.2873` n `8`; equity avg `0.1779` n `168`; fx avg `0.0118` n `6`; index avg `0.0096` n `27`; metal avg `0.0124` n `20`; unknown avg `0.7896` n `1059`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1678`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1515`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1355`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.133`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0994`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0717`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0557`, n `668`, weak_sample_signal
