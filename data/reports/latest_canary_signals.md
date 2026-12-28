# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T01:37:27.461742+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.23` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0746` n `13`; crypto_alt avg `-0.1769` n `240`; crypto_major avg `-0.0801` n `8`; equity avg `-0.4603` n `206`; fx avg `0.0184` n `6`; index avg `-0.0517` n `27`; metal avg `0.0117` n `21`; unknown avg `0.1399` n `1371`
- 1h: commodity avg `-0.0068` n `13`; crypto_alt avg `-0.2497` n `240`; crypto_major avg `-0.2441` n `8`; equity avg `-0.8335` n `206`; fx avg `0.0535` n `6`; index avg `-0.0796` n `27`; metal avg `-0.0038` n `21`; unknown avg `-0.1212` n `1337`
- 4h: commodity avg `-0.4744` n `13`; crypto_alt avg `-1.164` n `240`; crypto_major avg `-0.7456` n `8`; equity avg `-1.218` n `206`; fx avg `0.0541` n `6`; index avg `-0.1533` n `27`; metal avg `-0.1803` n `21`; unknown avg `189.137` n `1285`
- 24h: commodity avg `-0.5026` n `13`; crypto_alt avg `-1.3626` n `240`; crypto_major avg `-0.6711` n `8`; equity avg `-0.9724` n `206`; fx avg `0.0771` n `6`; index avg `-0.115` n `27`; metal avg `-0.1098` n `21`; unknown avg `172.6437` n `1001`

## Correlations

- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1405`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.138`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1316`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1291`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
