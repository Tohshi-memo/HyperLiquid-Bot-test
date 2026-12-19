# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T12:07:30.201144+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0046` n `13`; crypto_alt avg `-0.1139` n `240`; crypto_major avg `-0.1472` n `8`; equity avg `-0.0306` n `170`; fx avg `0.0` n `6`; index avg `-0.0052` n `27`; metal avg `0.0055` n `21`; unknown avg `0.2103` n `1254`
- 1h: commodity avg `-0.0117` n `13`; crypto_alt avg `-0.0829` n `240`; crypto_major avg `-0.0561` n `8`; equity avg `-0.0575` n `170`; fx avg `0.001` n `6`; index avg `-0.0103` n `27`; metal avg `0.0069` n `21`; unknown avg `0.4572` n `1258`
- 4h: commodity avg `-0.0175` n `13`; crypto_alt avg `-0.1662` n `240`; crypto_major avg `-0.1535` n `8`; equity avg `-0.1164` n `170`; fx avg `-0.0145` n `6`; index avg `-0.0167` n `27`; metal avg `0.009` n `21`; unknown avg `0.579` n `1186`
- 24h: commodity avg `0.0726` n `13`; crypto_alt avg `4.304` n `240`; crypto_major avg `5.9057` n `8`; equity avg `2.6985` n `170`; fx avg `-0.074` n `6`; index avg `0.1822` n `27`; metal avg `0.2506` n `21`; unknown avg `8.6792` n `953`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0762`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0672`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0662`, n `668`, weak_sample_signal
