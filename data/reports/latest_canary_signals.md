# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T01:22:26.516214+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.03` - Polymarket crypto volume is unusually high.
- 4h_commodity_crypto_divergence: score `-2.6886` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-2.0361` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.0355` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0038` n `13`; crypto_alt avg `-0.437` n `240`; crypto_major avg `-0.2089` n `8`; equity avg `-0.0415` n `212`; fx avg `-0.0028` n `6`; index avg `-0.0054` n `27`; metal avg `-0.0347` n `21`; unknown avg `-0.3284` n `1503`
- 1h: commodity avg `0.1228` n `13`; crypto_alt avg `-0.6467` n `240`; crypto_major avg `-0.1547` n `8`; equity avg `0.0495` n `212`; fx avg `-0.0137` n `6`; index avg `-0.0026` n `27`; metal avg `-0.063` n `21`; unknown avg `0.0904` n `1479`
- 4h: commodity avg `0.5184` n `13`; crypto_alt avg `-2.7354` n `240`; crypto_major avg `-2.1702` n `8`; equity avg `-0.8399` n `212`; fx avg `-0.0395` n `6`; index avg `-0.1347` n `27`; metal avg `-0.1341` n `21`; unknown avg `1.8095` n `1427`
- 24h: commodity avg `0.9746` n `13`; crypto_alt avg `-3.1311` n `240`; crypto_major avg `-2.9838` n `8`; equity avg `-1.0388` n `212`; fx avg `-0.025` n `6`; index avg `-0.1645` n `27`; metal avg `-0.172` n `21`; unknown avg `1.1828` n `1129`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1414`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1301`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1292`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1288`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1255`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.125`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1241`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1236`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1202`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1139`, n `668`, weak_sample_signal
