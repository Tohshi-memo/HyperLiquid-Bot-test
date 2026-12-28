# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T05:07:28.868414+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.98` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.2594` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0098` n `13`; crypto_alt avg `0.1431` n `240`; crypto_major avg `0.0381` n `8`; equity avg `-0.0086` n `206`; fx avg `0.0023` n `6`; index avg `-0.0023` n `27`; metal avg `0.0108` n `21`; unknown avg `0.2942` n `1358`
- 1h: commodity avg `0.0304` n `13`; crypto_alt avg `-0.2031` n `240`; crypto_major avg `-0.2159` n `8`; equity avg `-0.3957` n `206`; fx avg `0.0194` n `6`; index avg `-0.0301` n `27`; metal avg `0.173` n `21`; unknown avg `0.2255` n `1356`
- 4h: commodity avg `0.1857` n `13`; crypto_alt avg `-1.0831` n `240`; crypto_major avg `-1.335` n `8`; equity avg `-1.0172` n `206`; fx avg `-0.0294` n `6`; index avg `-0.0756` n `27`; metal avg `-0.1951` n `21`; unknown avg `7.6245` n `1311`
- 24h: commodity avg `-0.3552` n `13`; crypto_alt avg `-1.9734` n `240`; crypto_major avg `-1.4656` n `8`; equity avg `-1.1751` n `206`; fx avg `0.0482` n `6`; index avg `-0.0975` n `27`; metal avg `-0.2044` n `21`; unknown avg `156.9944` n `1101`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.156`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1556`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1112`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1067`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0987`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0855`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0799`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
