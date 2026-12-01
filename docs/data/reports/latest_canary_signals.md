# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T22:52:28.945066+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.4884` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0185` n `13`; crypto_alt avg `-0.1436` n `240`; crypto_major avg `-0.1449` n `8`; equity avg `-0.1888` n `168`; fx avg `-0.0047` n `6`; index avg `-0.0167` n `27`; metal avg `0.0082` n `21`; unknown avg `2.9361` n `1258`
- 1h: commodity avg `0.0075` n `13`; crypto_alt avg `-0.7606` n `240`; crypto_major avg `-0.9278` n `8`; equity avg `-0.7798` n `168`; fx avg `0.0099` n `6`; index avg `-0.0523` n `27`; metal avg `-0.0073` n `21`; unknown avg `9.7573` n `1244`
- 4h: commodity avg `0.0466` n `13`; crypto_alt avg `-1.6737` n `240`; crypto_major avg `-1.5379` n `8`; equity avg `-1.1936` n `168`; fx avg `-0.0013` n `6`; index avg `-0.0495` n `27`; metal avg `-0.0778` n `21`; unknown avg `6.5096` n `1208`
- 24h: commodity avg `1.2811` n `13`; crypto_alt avg `0.7276` n `240`; crypto_major avg `0.5133` n `8`; equity avg `1.6065` n `168`; fx avg `0.0923` n `6`; index avg `0.2043` n `27`; metal avg `0.0437` n `21`; unknown avg `26.0838` n `1088`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0851`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0623`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0614`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0592`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0555`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0544`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0496`, n `668`, weak_sample_signal
