# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T15:22:38.786236+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.45` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0118` n `13`; crypto_alt avg `-0.2904` n `240`; crypto_major avg `-0.4371` n `8`; equity avg `-0.4793` n `188`; fx avg `-0.0044` n `6`; index avg `-0.0434` n `27`; metal avg `-0.0675` n `21`; unknown avg `-0.297` n `1378`
- 1h: commodity avg `-0.0264` n `13`; crypto_alt avg `-0.4104` n `240`; crypto_major avg `-0.7798` n `8`; equity avg `0.1412` n `188`; fx avg `-0.0063` n `6`; index avg `0.0294` n `27`; metal avg `-0.0169` n `21`; unknown avg `0.3576` n `1352`
- 4h: commodity avg `-0.1585` n `13`; crypto_alt avg `-0.7134` n `240`; crypto_major avg `-1.4809` n `8`; equity avg `-0.3527` n `188`; fx avg `-0.0267` n `6`; index avg `-0.0309` n `27`; metal avg `-0.251` n `21`; unknown avg `73.3514` n `1344`
- 24h: commodity avg `-0.9085` n `13`; crypto_alt avg `1.4597` n `240`; crypto_major avg `1.3825` n `8`; equity avg `-0.4637` n `188`; fx avg `-0.0793` n `6`; index avg `0.0272` n `27`; metal avg `-0.2141` n `21`; unknown avg `2.0086` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1976`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1447`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1096`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1023`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0782`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0572`, n `668`, weak_sample_signal
