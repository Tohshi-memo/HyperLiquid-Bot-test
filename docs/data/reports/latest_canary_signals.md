# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T14:07:29.538742+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0175` n `13`; crypto_alt avg `-0.0686` n `240`; crypto_major avg `0.0723` n `8`; equity avg `0.2255` n `186`; fx avg `0.0198` n `6`; index avg `0.0488` n `27`; metal avg `0.0356` n `21`; unknown avg `0.4978` n `1271`
- 1h: commodity avg `0.1923` n `13`; crypto_alt avg `-0.4035` n `240`; crypto_major avg `-0.2026` n `8`; equity avg `-0.1074` n `186`; fx avg `0.0319` n `6`; index avg `-0.0605` n `27`; metal avg `-0.0762` n `21`; unknown avg `0.3378` n `1271`
- 4h: commodity avg `0.3983` n `13`; crypto_alt avg `-0.8283` n `240`; crypto_major avg `-0.5888` n `8`; equity avg `-0.5922` n `186`; fx avg `0.0711` n `6`; index avg `-0.067` n `27`; metal avg `-0.1502` n `21`; unknown avg `0.3069` n `1237`
- 24h: commodity avg `0.1787` n `13`; crypto_alt avg `-3.855` n `240`; crypto_major avg `-2.8321` n `8`; equity avg `0.6262` n `186`; fx avg `-0.0592` n `6`; index avg `0.0442` n `27`; metal avg `-0.1822` n `21`; unknown avg `0.0999` n `859`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1234`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0889`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0727`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0709`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0672`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0577`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0572`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0571`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0558`, n `668`, weak_sample_signal
