# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T20:37:32.709360+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.87` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0039` n `13`; crypto_alt avg `0.0405` n `240`; crypto_major avg `0.2016` n `8`; equity avg `0.0145` n `212`; fx avg `0.0034` n `6`; index avg `0.0056` n `27`; metal avg `-0.0004` n `21`; unknown avg `10.3956` n `1558`
- 1h: commodity avg `0.0935` n `13`; crypto_alt avg `-0.0713` n `240`; crypto_major avg `0.2121` n `8`; equity avg `0.0653` n `212`; fx avg `0.0` n `6`; index avg `0.0147` n `27`; metal avg `0.0036` n `21`; unknown avg `28.4696` n `1512`
- 4h: commodity avg `-0.1401` n `13`; crypto_alt avg `1.0606` n `240`; crypto_major avg `1.2237` n `8`; equity avg `0.3931` n `212`; fx avg `0.0` n `6`; index avg `0.0536` n `27`; metal avg `0.0556` n `21`; unknown avg `28.773` n `1438`
- 24h: commodity avg `2.2453` n `13`; crypto_alt avg `-4.2431` n `240`; crypto_major avg `-3.661` n `8`; equity avg `-2.0931` n `212`; fx avg `-0.0485` n `6`; index avg `-0.2917` n `27`; metal avg `-0.2259` n `21`; unknown avg `158.6995` n `1037`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2351`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.173`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1529`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1449`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1427`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1263`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1238`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1192`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1042`, n `668`, weak_sample_signal
