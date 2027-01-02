# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T12:37:28.638091+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.85` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0223` n `13`; crypto_alt avg `-0.2329` n `240`; crypto_major avg `-0.3658` n `8`; equity avg `-0.0338` n `212`; fx avg `-0.0003` n `6`; index avg `-0.0012` n `27`; metal avg `0.0107` n `21`; unknown avg `9.2902` n `1556`
- 1h: commodity avg `-0.0234` n `13`; crypto_alt avg `0.0511` n `240`; crypto_major avg `-0.2689` n `8`; equity avg `0.03` n `212`; fx avg `0.011` n `6`; index avg `0.017` n `27`; metal avg `0.022` n `21`; unknown avg `7.0909` n `1502`
- 4h: commodity avg `0.9042` n `13`; crypto_alt avg `0.2173` n `240`; crypto_major avg `0.3555` n `8`; equity avg `0.0541` n `212`; fx avg `0.0036` n `6`; index avg `0.0166` n `27`; metal avg `0.0679` n `21`; unknown avg `1.8232` n `1499`
- 24h: commodity avg `2.8818` n `13`; crypto_alt avg `-5.0315` n `240`; crypto_major avg `-4.2595` n `8`; equity avg `-2.2353` n `212`; fx avg `-0.0181` n `6`; index avg `-0.3251` n `27`; metal avg `-0.1639` n `21`; unknown avg `2.1337` n `1057`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.3296`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1938`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1893`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1806`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.169`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1456`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1406`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1274`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1134`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1121`, n `668`, weak_sample_signal
