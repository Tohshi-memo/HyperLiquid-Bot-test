# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T19:07:28.086317+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.19` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0551` n `13`; crypto_alt avg `-0.2828` n `240`; crypto_major avg `-0.3906` n `8`; equity avg `-0.0344` n `212`; fx avg `0.0013` n `6`; index avg `-0.0047` n `27`; metal avg `-0.0209` n `21`; unknown avg `3.9789` n `1532`
- 1h: commodity avg `-0.0001` n `13`; crypto_alt avg `-0.1883` n `240`; crypto_major avg `-0.3362` n `8`; equity avg `-0.0014` n `212`; fx avg `-0.0033` n `6`; index avg `-0.0062` n `27`; metal avg `-0.019` n `21`; unknown avg `8.0793` n `1508`
- 4h: commodity avg `-0.5716` n `13`; crypto_alt avg `0.9259` n `240`; crypto_major avg `1.0416` n `8`; equity avg `0.2943` n `212`; fx avg `0.0103` n `6`; index avg `0.0194` n `27`; metal avg `0.0164` n `21`; unknown avg `7.359` n `1444`
- 24h: commodity avg `2.3116` n `13`; crypto_alt avg `-4.2984` n `240`; crypto_major avg `-4.0578` n `8`; equity avg `-2.235` n `212`; fx avg `-0.0592` n `6`; index avg `-0.3316` n `27`; metal avg `-0.2772` n `21`; unknown avg `158.2321` n `1045`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2183`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.174`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.149`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1368`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1361`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1239`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1198`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1062`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1013`, n `668`, weak_sample_signal
