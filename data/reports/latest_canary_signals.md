# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T16:07:56.548329+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.16` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0091` n `13`; crypto_alt avg `-0.1966` n `240`; crypto_major avg `-0.1488` n `8`; equity avg `-0.1542` n `206`; fx avg `-0.013` n `6`; index avg `-0.0122` n `27`; metal avg `0.0394` n `21`; unknown avg `2.1581` n `1308`
- 1h: commodity avg `-0.1856` n `13`; crypto_alt avg `-0.2749` n `240`; crypto_major avg `-0.1098` n `8`; equity avg `-0.3339` n `206`; fx avg `-0.0161` n `6`; index avg `-0.0211` n `27`; metal avg `0.0649` n `21`; unknown avg `0.0522` n `1306`
- 4h: commodity avg `-0.5845` n `13`; crypto_alt avg `-0.2658` n `240`; crypto_major avg `0.2593` n `8`; equity avg `0.3734` n `206`; fx avg `-0.0416` n `6`; index avg `0.0568` n `27`; metal avg `-0.01` n `21`; unknown avg `0.5678` n `1306`
- 24h: commodity avg `-0.9144` n `13`; crypto_alt avg `-3.7613` n `240`; crypto_major avg `-2.8209` n `8`; equity avg `-1.9567` n `206`; fx avg `0.0697` n `6`; index avg `-0.1236` n `27`; metal avg `-0.4473` n `21`; unknown avg `1.919` n `987`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1871`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1346`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1195`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1106`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1058`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0942`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
