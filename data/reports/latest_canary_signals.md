# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T10:37:48.995151+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.
- 4h_index_leads_crypto: score `1.1182` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0142` n `13`; crypto_alt avg `-0.1283` n `240`; crypto_major avg `-0.2798` n `8`; equity avg `-0.0651` n `169`; fx avg `0.0005` n `6`; index avg `-0.0079` n `27`; metal avg `-0.0053` n `21`; unknown avg `0.1055` n `1274`
- 1h: commodity avg `0.0078` n `13`; crypto_alt avg `-0.2604` n `240`; crypto_major avg `-0.6891` n `8`; equity avg `-0.2412` n `169`; fx avg `-0.0001` n `6`; index avg `-0.0199` n `27`; metal avg `-0.0112` n `21`; unknown avg `1.2003` n `1262`
- 4h: commodity avg `-0.0339` n `13`; crypto_alt avg `-0.8541` n `240`; crypto_major avg `-1.1328` n `8`; equity avg `-0.2582` n `169`; fx avg `-0.004` n `6`; index avg `-0.0146` n `27`; metal avg `-0.012` n `21`; unknown avg `1.382` n `1230`
- 24h: commodity avg `0.0636` n `13`; crypto_alt avg `0.5205` n `240`; crypto_major avg `0.4639` n `8`; equity avg `0.3682` n `169`; fx avg `0.0112` n `6`; index avg `0.0304` n `27`; metal avg `0.0377` n `21`; unknown avg `112.1739` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1514`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.145`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1122`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.109`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.093`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0849`, n `668`, weak_sample_signal
