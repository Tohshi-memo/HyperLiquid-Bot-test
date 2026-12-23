# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T13:52:38.129481+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0079` n `13`; crypto_alt avg `-0.2363` n `240`; crypto_major avg `-0.2282` n `8`; equity avg `-0.1759` n `188`; fx avg `-0.0027` n `6`; index avg `-0.0197` n `27`; metal avg `-0.0959` n `21`; unknown avg `-0.358` n `1372`
- 1h: commodity avg `-0.0667` n `13`; crypto_alt avg `-0.6042` n `240`; crypto_major avg `-0.9185` n `8`; equity avg `-0.4489` n `188`; fx avg `-0.0097` n `6`; index avg `-0.0466` n `27`; metal avg `-0.196` n `21`; unknown avg `94.4417` n `1356`
- 4h: commodity avg `0.1079` n `13`; crypto_alt avg `-0.4422` n `240`; crypto_major avg `-0.8518` n `8`; equity avg `-0.488` n `188`; fx avg `-0.0478` n `6`; index avg `-0.0493` n `27`; metal avg `-0.1796` n `21`; unknown avg `125.0102` n `1346`
- 24h: commodity avg `-0.7963` n `13`; crypto_alt avg `2.0452` n `240`; crypto_major avg `2.2179` n `8`; equity avg `-0.1244` n `188`; fx avg `-0.0851` n `6`; index avg `0.0747` n `27`; metal avg `0.1087` n `21`; unknown avg `2.6071` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1557`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0856`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0758`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0754`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0748`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.065`, n `668`, weak_sample_signal
