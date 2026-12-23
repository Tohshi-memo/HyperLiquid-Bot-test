# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T14:37:38.601843+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2987` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0587` n `13`; crypto_alt avg `-0.2403` n `240`; crypto_major avg `-0.5786` n `8`; equity avg `-0.1328` n `188`; fx avg `0.0101` n `6`; index avg `0.0016` n `27`; metal avg `0.0442` n `21`; unknown avg `-0.5701` n `1372`
- 1h: commodity avg `-0.2934` n `13`; crypto_alt avg `-0.5888` n `240`; crypto_major avg `-0.765` n `8`; equity avg `-0.2531` n `188`; fx avg `-0.0053` n `6`; index avg `-0.0223` n `27`; metal avg `-0.0485` n `21`; unknown avg `-0.4504` n `1354`
- 4h: commodity avg `-0.2381` n `13`; crypto_alt avg `-0.8055` n `240`; crypto_major avg `-1.3605` n `8`; equity avg `-0.7061` n `188`; fx avg `-0.034` n `6`; index avg `-0.0618` n `27`; metal avg `-0.1432` n `21`; unknown avg `73.4914` n `1344`
- 24h: commodity avg `-0.879` n `13`; crypto_alt avg `1.2365` n `240`; crypto_major avg `1.1306` n `8`; equity avg `-0.6132` n `188`; fx avg `-0.0831` n `6`; index avg `0.0169` n `27`; metal avg `0.0221` n `21`; unknown avg `0.9533` n `1118`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.177`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1293`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0906`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.074`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
