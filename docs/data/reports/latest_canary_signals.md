# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T02:22:27.168959+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.96` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.2727` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.1739` n `13`; crypto_alt avg `-0.2121` n `240`; crypto_major avg `-0.0149` n `8`; equity avg `0.0468` n `212`; fx avg `0.001` n `6`; index avg `0.0057` n `27`; metal avg `0.0175` n `21`; unknown avg `0.72` n `1497`
- 1h: commodity avg `0.1411` n `13`; crypto_alt avg `0.4067` n `240`; crypto_major avg `0.5976` n `8`; equity avg `0.2013` n `212`; fx avg `0.0042` n `6`; index avg `0.0166` n `27`; metal avg `0.0108` n `21`; unknown avg `3.5874` n `1469`
- 4h: commodity avg `0.5537` n `13`; crypto_alt avg `-2.2289` n `240`; crypto_major avg `-1.3962` n `8`; equity avg `-0.6146` n `212`; fx avg `-0.0146` n `6`; index avg `-0.1235` n `27`; metal avg `-0.1253` n `21`; unknown avg `40.9241` n `1445`
- 24h: commodity avg `1.1251` n `13`; crypto_alt avg `-2.8625` n `240`; crypto_major avg `-2.58` n `8`; equity avg `-0.9267` n `212`; fx avg `-0.0294` n `6`; index avg `-0.156` n `27`; metal avg `-0.1336` n `21`; unknown avg `1.5628` n `1121`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1957`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1388`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.131`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1255`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
