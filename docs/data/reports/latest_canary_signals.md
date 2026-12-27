# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T22:52:48.421361+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.
- 4h_index_leads_crypto: score `1.3017` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0356` n `13`; crypto_alt avg `-0.0002` n `240`; crypto_major avg `0.0114` n `8`; equity avg `0.0319` n `206`; fx avg `0.0058` n `6`; index avg `0.0044` n `27`; metal avg `0.0122` n `21`; unknown avg `0.7659` n `1369`
- 1h: commodity avg `-0.0156` n `13`; crypto_alt avg `-0.3934` n `240`; crypto_major avg `-0.2259` n `8`; equity avg `0.0115` n `206`; fx avg `-0.0062` n `6`; index avg `-0.0031` n `27`; metal avg `-0.0182` n `21`; unknown avg `0.7134` n `1313`
- 4h: commodity avg `-0.0616` n `13`; crypto_alt avg `-1.4515` n `240`; crypto_major avg `-1.2692` n `8`; equity avg `0.0474` n `206`; fx avg `0.0189` n `6`; index avg `0.0325` n `27`; metal avg `-0.0474` n `21`; unknown avg `3.4393` n `1195`
- 24h: commodity avg `-0.1002` n `13`; crypto_alt avg `-0.8595` n `240`; crypto_major avg `-0.0318` n `8`; equity avg `0.2806` n `206`; fx avg `-0.0128` n `6`; index avg `0.0472` n `27`; metal avg `0.062` n `21`; unknown avg `172.5691` n `1003`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1013`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0942`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.087`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0848`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
