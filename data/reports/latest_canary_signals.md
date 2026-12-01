# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T23:07:29.147899+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1666` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0369` n `13`; crypto_alt avg `0.1839` n `240`; crypto_major avg `0.2967` n `8`; equity avg `0.2289` n `168`; fx avg `0.0023` n `6`; index avg `0.0263` n `27`; metal avg `0.0037` n `21`; unknown avg `259.1482` n `1244`
- 1h: commodity avg `-0.0185` n `13`; crypto_alt avg `-0.4882` n `240`; crypto_major avg `-0.4858` n `8`; equity avg `-0.4079` n `168`; fx avg `-0.0071` n `6`; index avg `-0.0237` n `27`; metal avg `-0.0198` n `21`; unknown avg `-0.1997` n `1234`
- 4h: commodity avg `-0.0381` n `13`; crypto_alt avg `-1.4759` n `240`; crypto_major avg `-1.1988` n `8`; equity avg `-1.1014` n `168`; fx avg `-0.0075` n `6`; index avg `-0.0322` n `27`; metal avg `-0.0582` n `21`; unknown avg `6.4875` n `1196`
- 24h: commodity avg `1.2081` n `13`; crypto_alt avg `0.4063` n `240`; crypto_major avg `0.2705` n `8`; equity avg `1.2122` n `168`; fx avg `0.0889` n `6`; index avg `0.1449` n `27`; metal avg `-0.0506` n `21`; unknown avg `12.1193` n `1074`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.059`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0579`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0553`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0542`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0503`, n `668`, weak_sample_signal
