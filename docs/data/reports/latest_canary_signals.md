# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T06:37:24.684692+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0475` n `13`; crypto_alt avg `0.0644` n `240`; crypto_major avg `-0.1269` n `8`; equity avg `0.0359` n `168`; fx avg `0.0281` n `6`; index avg `-0.0156` n `27`; metal avg `0.1076` n `21`; unknown avg `0.3989` n `1264`
- 1h: commodity avg `0.0462` n `13`; crypto_alt avg `-0.3358` n `240`; crypto_major avg `-0.336` n `8`; equity avg `-0.3068` n `168`; fx avg `0.0342` n `6`; index avg `-0.0576` n `27`; metal avg `0.0375` n `21`; unknown avg `163.0183` n `1238`
- 4h: commodity avg `0.1347` n `13`; crypto_alt avg `0.0722` n `240`; crypto_major avg `0.1417` n `8`; equity avg `-0.5896` n `168`; fx avg `0.0328` n `6`; index avg `-0.1176` n `27`; metal avg `0.4475` n `21`; unknown avg `6.4174` n `1222`
- 24h: commodity avg `1.0413` n `13`; crypto_alt avg `-0.9233` n `240`; crypto_major avg `-0.7633` n `8`; equity avg `0.9276` n `168`; fx avg `0.0346` n `6`; index avg `0.0658` n `27`; metal avg `0.0099` n `21`; unknown avg `2.2252` n `1102`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0604`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0546`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0496`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0471`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0467`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0427`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0392`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0386`, n `668`, weak_sample_signal
