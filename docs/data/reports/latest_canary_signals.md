# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T15:07:28.773232+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.1549` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0325` n `13`; crypto_alt avg `-0.2517` n `240`; crypto_major avg `-0.1976` n `8`; equity avg `-0.8319` n `169`; fx avg `0.0004` n `6`; index avg `-0.0622` n `27`; metal avg `-0.079` n `21`; unknown avg `2.2761` n `1245`
- 1h: commodity avg `0.0295` n `13`; crypto_alt avg `-1.1088` n `240`; crypto_major avg `-1.2545` n `8`; equity avg `-1.4072` n `169`; fx avg `0.0167` n `6`; index avg `-0.0996` n `27`; metal avg `0.01` n `21`; unknown avg `30.4385` n `1251`
- 4h: commodity avg `-0.2468` n `13`; crypto_alt avg `-0.5377` n `240`; crypto_major avg `-0.136` n `8`; equity avg `-1.0208` n `169`; fx avg `0.0341` n `6`; index avg `-0.0579` n `27`; metal avg `0.7048` n `21`; unknown avg `1.6612` n `1221`
- 24h: commodity avg `-0.6359` n `13`; crypto_alt avg `-2.8709` n `240`; crypto_major avg `-1.9276` n `8`; equity avg `-2.6695` n `169`; fx avg `0.0134` n `6`; index avg `-0.324` n `27`; metal avg `-0.2333` n `21`; unknown avg `341.341` n `1095`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1147`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0933`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
