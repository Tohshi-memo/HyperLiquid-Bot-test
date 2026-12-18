# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T12:07:33.720920+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0181` n `13`; crypto_alt avg `0.1206` n `240`; crypto_major avg `-0.0197` n `8`; equity avg `0.2185` n `170`; fx avg `0.0005` n `6`; index avg `0.0188` n `27`; metal avg `0.0493` n `21`; unknown avg `0.6708` n `1249`
- 1h: commodity avg `0.0359` n `13`; crypto_alt avg `-0.2255` n `240`; crypto_major avg `-0.238` n `8`; equity avg `0.3965` n `170`; fx avg `-0.0235` n `6`; index avg `0.046` n `27`; metal avg `0.0132` n `21`; unknown avg `-0.1327` n `1249`
- 4h: commodity avg `-0.0593` n `13`; crypto_alt avg `-0.469` n `240`; crypto_major avg `0.0192` n `8`; equity avg `0.8285` n `170`; fx avg `0.0434` n `6`; index avg `0.0846` n `27`; metal avg `-0.1649` n `21`; unknown avg `-0.3843` n `1227`
- 24h: commodity avg `-0.3354` n `13`; crypto_alt avg `0.1882` n `240`; crypto_major avg `-1.3452` n `8`; equity avg `1.3502` n `170`; fx avg `0.0369` n `6`; index avg `0.2009` n `27`; metal avg `-0.1934` n `21`; unknown avg `280.5272` n `1110`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1276`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1207`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
