# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T07:37:40.551486+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.95` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.2115` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0344` n `13`; crypto_alt avg `0.0596` n `240`; crypto_major avg `0.0129` n `8`; equity avg `-0.0755` n `206`; fx avg `0.0141` n `6`; index avg `-0.0041` n `27`; metal avg `-0.0566` n `21`; unknown avg `7.857` n `1380`
- 1h: commodity avg `-0.0458` n `13`; crypto_alt avg `-0.6949` n `240`; crypto_major avg `-0.9788` n `8`; equity avg `-0.6942` n `206`; fx avg `0.0194` n `6`; index avg `-0.0496` n `27`; metal avg `-0.1777` n `21`; unknown avg `5.2199` n `1358`
- 4h: commodity avg `0.0146` n `13`; crypto_alt avg `-1.0581` n `240`; crypto_major avg `-1.2961` n `8`; equity avg `-1.5103` n `206`; fx avg `0.0607` n `6`; index avg `-0.0846` n `27`; metal avg `-0.0462` n `21`; unknown avg `4.1772` n `1306`
- 24h: commodity avg `-0.415` n `13`; crypto_alt avg `-3.4185` n `240`; crypto_major avg `-3.0834` n `8`; equity avg `-2.3699` n `206`; fx avg `0.0867` n `6`; index avg `-0.1719` n `27`; metal avg `-0.4233` n `21`; unknown avg `521.1618` n `1103`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1171`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1084`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1077`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1026`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
