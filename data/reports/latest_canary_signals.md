# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T09:52:32.265571+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.89` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.1344` n `13`; crypto_alt avg `-0.1404` n `240`; crypto_major avg `-0.0727` n `8`; equity avg `-0.0373` n `212`; fx avg `-0.0047` n `6`; index avg `-0.0077` n `27`; metal avg `-0.0134` n `21`; unknown avg `0.7891` n `1547`
- 1h: commodity avg `0.1612` n `13`; crypto_alt avg `-0.0028` n `240`; crypto_major avg `0.2174` n `8`; equity avg `0.1267` n `212`; fx avg `-0.0034` n `6`; index avg `0.0262` n `27`; metal avg `0.0255` n `21`; unknown avg `4.7114` n `1525`
- 4h: commodity avg `0.5601` n `13`; crypto_alt avg `-0.2168` n `240`; crypto_major avg `-0.0` n `8`; equity avg `-0.5734` n `212`; fx avg `-0.0139` n `6`; index avg `-0.0933` n `27`; metal avg `0.0104` n `21`; unknown avg `10.1353` n `1337`
- 24h: commodity avg `2.2314` n `13`; crypto_alt avg `-4.4643` n `240`; crypto_major avg `-4.2454` n `8`; equity avg `-2.2382` n `212`; fx avg `-0.035` n `6`; index avg `-0.3183` n `27`; metal avg `-0.2088` n `21`; unknown avg `10.3311` n `1057`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2706`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1529`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1502`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1489`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1427`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1418`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1293`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1263`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1229`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1125`, n `668`, weak_sample_signal
