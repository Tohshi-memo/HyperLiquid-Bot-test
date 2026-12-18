# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T09:07:31.986443+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0607` n `13`; crypto_alt avg `-0.2005` n `240`; crypto_major avg `-0.1984` n `8`; equity avg `-0.1113` n `170`; fx avg `0.0162` n `6`; index avg `-0.0198` n `27`; metal avg `-0.095` n `21`; unknown avg `-0.084` n `1247`
- 1h: commodity avg `-0.1653` n `13`; crypto_alt avg `-0.33` n `240`; crypto_major avg `-0.1475` n `8`; equity avg `0.1666` n `170`; fx avg `0.0324` n `6`; index avg `0.0169` n `27`; metal avg `-0.1434` n `21`; unknown avg `-0.2221` n `1237`
- 4h: commodity avg `-0.3131` n `13`; crypto_alt avg `-0.2331` n `240`; crypto_major avg `0.08` n `8`; equity avg `0.3818` n `170`; fx avg `0.0575` n `6`; index avg `0.0361` n `27`; metal avg `-0.1033` n `21`; unknown avg `0.1883` n `1147`
- 24h: commodity avg `-0.3786` n `13`; crypto_alt avg `0.928` n `240`; crypto_major avg `-0.3198` n `8`; equity avg `1.2353` n `170`; fx avg `-0.0211` n `6`; index avg `0.1846` n `27`; metal avg `-0.1359` n `21`; unknown avg `280.8382` n `1110`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1343`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.132`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1238`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1094`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1048`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1012`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
