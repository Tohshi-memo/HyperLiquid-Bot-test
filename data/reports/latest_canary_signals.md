# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T23:52:28.181730+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0483` n `13`; crypto_alt avg `0.1713` n `240`; crypto_major avg `0.2311` n `8`; equity avg `0.2074` n `169`; fx avg `-0.0126` n `6`; index avg `0.0441` n `27`; metal avg `0.055` n `21`; unknown avg `58.1109` n `1271`
- 1h: commodity avg `-0.0251` n `13`; crypto_alt avg `0.5583` n `240`; crypto_major avg `0.8079` n `8`; equity avg `0.3588` n `169`; fx avg `0.0063` n `6`; index avg `0.0783` n `27`; metal avg `0.2277` n `21`; unknown avg `41.9997` n `1249`
- 4h: commodity avg `-0.1217` n `13`; crypto_alt avg `-0.3386` n `240`; crypto_major avg `-0.7617` n `8`; equity avg `-0.4557` n `169`; fx avg `-0.0735` n `6`; index avg `-0.0149` n `27`; metal avg `0.1714` n `21`; unknown avg `87.2149` n `1195`
- 24h: commodity avg `-0.0299` n `13`; crypto_alt avg `4.213` n `240`; crypto_major avg `6.6733` n `8`; equity avg `1.8386` n `169`; fx avg `-0.0531` n `6`; index avg `0.2591` n `27`; metal avg `0.3867` n `21`; unknown avg `83.4353` n `1035`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1789`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.155`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1485`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1196`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1012`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1009`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0939`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
