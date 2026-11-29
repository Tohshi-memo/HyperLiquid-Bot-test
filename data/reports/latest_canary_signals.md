# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T11:07:26.295496+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1854` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0119` n `13`; crypto_alt avg `0.1958` n `239`; crypto_major avg `0.4684` n `8`; equity avg `0.0801` n `168`; fx avg `-0.0107` n `6`; index avg `0.0033` n `27`; metal avg `0.0218` n `20`; unknown avg `2.9729` n `1250`
- 1h: commodity avg `0.0232` n `13`; crypto_alt avg `-0.2185` n `238`; crypto_major avg `0.1387` n `8`; equity avg `0.0514` n `151`; fx avg `-0.0118` n `6`; index avg `0.0063` n `27`; metal avg `-0.003` n `20`; unknown avg `1.628` n `1248`
- 4h: commodity avg `-0.0266` n `13`; crypto_alt avg `-1.2214` n `239`; crypto_major avg `-1.2422` n `8`; equity avg `-0.556` n `168`; fx avg `-0.0073` n `6`; index avg `-0.0568` n `27`; metal avg `-0.1014` n `20`; unknown avg `67.3328` n `1152`
- 24h: commodity avg `0.0822` n `13`; crypto_alt avg `-2.9518` n `239`; crypto_major avg `-1.1884` n `8`; equity avg `0.1974` n `168`; fx avg `0.0001` n `6`; index avg `0.0462` n `27`; metal avg `-0.0965` n `20`; unknown avg `48.0905` n `1075`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1424`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0902`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0779`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0617`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0603`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0583`, n `668`, weak_sample_signal
