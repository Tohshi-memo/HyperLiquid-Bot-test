# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T12:07:29.492387+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0594` n `13`; crypto_alt avg `-0.1639` n `240`; crypto_major avg `-0.1519` n `8`; equity avg `-0.2543` n `172`; fx avg `0.007` n `6`; index avg `-0.0196` n `27`; metal avg `-0.0119` n `21`; unknown avg `0.3661` n `1271`
- 1h: commodity avg `-0.07` n `13`; crypto_alt avg `-0.3388` n `240`; crypto_major avg `0.0974` n `8`; equity avg `-0.2284` n `172`; fx avg `-0.0017` n `6`; index avg `-0.0073` n `27`; metal avg `-0.0531` n `21`; unknown avg `0.1509` n `1257`
- 4h: commodity avg `0.0864` n `13`; crypto_alt avg `-1.3809` n `240`; crypto_major avg `-1.2837` n `8`; equity avg `-0.4045` n `172`; fx avg `0.0569` n `6`; index avg `0.0163` n `27`; metal avg `-0.0015` n `21`; unknown avg `1.2765` n `1119`
- 24h: commodity avg `-0.0634` n `13`; crypto_alt avg `-3.0956` n `240`; crypto_major avg `-2.6123` n `8`; equity avg `1.0085` n `172`; fx avg `-0.1085` n `6`; index avg `0.113` n `27`; metal avg `-0.0578` n `21`; unknown avg `1.9399` n `877`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1193`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0699`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0682`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0675`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0666`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0576`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0559`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0534`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0527`, n `668`, weak_sample_signal
