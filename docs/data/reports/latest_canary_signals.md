# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T18:22:25.750190+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0293` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0024` n `13`; crypto_alt avg `0.0965` n `240`; crypto_major avg `0.0175` n `8`; equity avg `-0.0274` n `170`; fx avg `0.0041` n `6`; index avg `-0.0003` n `27`; metal avg `0.0029` n `21`; unknown avg `0.0199` n `1280`
- 1h: commodity avg `-0.0041` n `13`; crypto_alt avg `-0.3058` n `240`; crypto_major avg `-0.6547` n `8`; equity avg `-0.1612` n `170`; fx avg `-0.0004` n `6`; index avg `-0.0033` n `27`; metal avg `-0.0064` n `21`; unknown avg `0.1523` n `1240`
- 4h: commodity avg `-0.0052` n `13`; crypto_alt avg `-0.5845` n `240`; crypto_major avg `-1.0454` n `8`; equity avg `-0.2217` n `170`; fx avg `0.0141` n `6`; index avg `-0.0161` n `27`; metal avg `-0.0176` n `21`; unknown avg `0.3988` n `1214`
- 24h: commodity avg `-0.166` n `13`; crypto_alt avg `1.4442` n `240`; crypto_major avg `1.9103` n `8`; equity avg `0.8235` n `170`; fx avg `0.0542` n `6`; index avg `0.0079` n `27`; metal avg `0.0121` n `21`; unknown avg `25.7594` n `915`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1158`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0754`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0708`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0645`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0569`, n `668`, weak_sample_signal
