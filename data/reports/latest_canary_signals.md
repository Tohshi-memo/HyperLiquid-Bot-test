# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T07:22:32.190977+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.49` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.2734` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.1034` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.1118` n `13`; crypto_alt avg `-0.524` n `240`; crypto_major avg `-0.8402` n `8`; equity avg `-0.5271` n `206`; fx avg `0.0058` n `6`; index avg `-0.0403` n `27`; metal avg `-0.0788` n `21`; unknown avg `0.6977` n `1380`
- 1h: commodity avg `-0.0695` n `13`; crypto_alt avg `-0.8353` n `240`; crypto_major avg `-1.146` n `8`; equity avg `-0.6144` n `206`; fx avg `0.0206` n `6`; index avg `-0.0426` n `27`; metal avg `-0.1459` n `21`; unknown avg `0.4065` n `1354`
- 4h: commodity avg `-0.0524` n `13`; crypto_alt avg `-1.1454` n `240`; crypto_major avg `-1.3532` n `8`; equity avg `-1.4362` n `206`; fx avg `0.0475` n `6`; index avg `-0.0798` n `27`; metal avg `0.0032` n `21`; unknown avg `0.513` n `1298`
- 24h: commodity avg `-0.4623` n `13`; crypto_alt avg `-3.4646` n `240`; crypto_major avg `-2.9832` n `8`; equity avg `-2.2949` n `206`; fx avg `0.072` n `6`; index avg `-0.1648` n `27`; metal avg `-0.3659` n `21`; unknown avg `521.3776` n `1101`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1141`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1133`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1091`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1046`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
