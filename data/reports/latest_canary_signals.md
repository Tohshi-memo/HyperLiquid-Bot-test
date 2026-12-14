# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T16:22:36.592907+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.024` n `13`; crypto_alt avg `-0.1012` n `240`; crypto_major avg `-0.0741` n `8`; equity avg `-0.1144` n `169`; fx avg `0.0087` n `6`; index avg `-0.0017` n `27`; metal avg `-0.0574` n `21`; unknown avg `2.7339` n `1269`
- 1h: commodity avg `-0.1457` n `13`; crypto_alt avg `-0.2055` n `240`; crypto_major avg `-0.1532` n `8`; equity avg `-0.6023` n `169`; fx avg `0.0083` n `6`; index avg `-0.0424` n `27`; metal avg `-0.0849` n `21`; unknown avg `2.8442` n `1253`
- 4h: commodity avg `-0.1012` n `13`; crypto_alt avg `0.1877` n `240`; crypto_major avg `0.3709` n `8`; equity avg `0.7779` n `169`; fx avg `-0.0509` n `6`; index avg `0.114` n `27`; metal avg `-0.2256` n `21`; unknown avg `0.152` n `1251`
- 24h: commodity avg `-0.0846` n `13`; crypto_alt avg `-0.3051` n `240`; crypto_major avg `-0.3217` n `8`; equity avg `0.0095` n `169`; fx avg `-0.0783` n `6`; index avg `0.0567` n `27`; metal avg `-0.6887` n `21`; unknown avg `1.3499` n `1017`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1691`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1136`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1131`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1094`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1038`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0866`, n `668`, weak_sample_signal
