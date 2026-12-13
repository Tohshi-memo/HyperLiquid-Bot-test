# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T14:22:40.860667+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `79.67` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0088` n `13`; crypto_alt avg `0.0363` n `240`; crypto_major avg `0.0443` n `8`; equity avg `0.0258` n `169`; fx avg `-0.0004` n `6`; index avg `0.0025` n `27`; metal avg `-0.0028` n `21`; unknown avg `0.6149` n `1279`
- 1h: commodity avg `0.018` n `13`; crypto_alt avg `0.1298` n `240`; crypto_major avg `0.1534` n `8`; equity avg `0.0241` n `169`; fx avg `0.0123` n `6`; index avg `-0.0017` n `27`; metal avg `-0.0112` n `21`; unknown avg `1.254` n `1267`
- 4h: commodity avg `-0.0108` n `13`; crypto_alt avg `-0.0659` n `240`; crypto_major avg `-0.1774` n `8`; equity avg `-0.0651` n `169`; fx avg `0.0065` n `6`; index avg `-0.0076` n `27`; metal avg `0.0008` n `21`; unknown avg `-0.1397` n `1220`
- 24h: commodity avg `0.0201` n `13`; crypto_alt avg `0.6339` n `240`; crypto_major avg `0.0399` n `8`; equity avg `0.1091` n `169`; fx avg `0.0113` n `6`; index avg `0.0129` n `27`; metal avg `0.0236` n `21`; unknown avg `2.0818` n `1107`

## Correlations

- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1555`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1486`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1371`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.104`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
