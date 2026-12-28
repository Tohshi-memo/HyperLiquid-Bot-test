# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T20:37:47.513249+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.84` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0366` n `13`; crypto_alt avg `-0.0774` n `240`; crypto_major avg `-0.2283` n `8`; equity avg `0.0552` n `206`; fx avg `0.0033` n `6`; index avg `0.0051` n `27`; metal avg `-0.0121` n `21`; unknown avg `4.2646` n `1370`
- 1h: commodity avg `0.0583` n `13`; crypto_alt avg `0.2359` n `240`; crypto_major avg `0.1382` n `8`; equity avg `0.1619` n `206`; fx avg `0.0107` n `6`; index avg `0.0056` n `27`; metal avg `0.023` n `21`; unknown avg `3.1746` n `1328`
- 4h: commodity avg `0.1753` n `13`; crypto_alt avg `0.5226` n `240`; crypto_major avg `0.4704` n `8`; equity avg `0.7705` n `206`; fx avg `0.0174` n `6`; index avg `0.0739` n `27`; metal avg `0.1075` n `21`; unknown avg `10.2086` n `1324`
- 24h: commodity avg `-0.7808` n `13`; crypto_alt avg `-3.3031` n `240`; crypto_major avg `-2.9349` n `8`; equity avg `-0.9687` n `206`; fx avg `0.0671` n `6`; index avg `-0.0318` n `27`; metal avg `-0.5014` n `21`; unknown avg `487.7324` n `995`

## Correlations

- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1236`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.12`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1169`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1122`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1052`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0994`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0977`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0966`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
