# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-19T23:22:29.144236+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0012` n `13`; crypto_alt avg `-0.093` n `240`; crypto_major avg `-0.017` n `8`; equity avg `0.0089` n `170`; fx avg `0.0` n `6`; index avg `0.0006` n `27`; metal avg `0.0017` n `21`; unknown avg `155.3027` n `1288`
- 1h: commodity avg `0.0062` n `13`; crypto_alt avg `-0.0435` n `240`; crypto_major avg `-0.0281` n `8`; equity avg `0.0107` n `170`; fx avg `0.0025` n `6`; index avg `-0.0024` n `27`; metal avg `-0.0067` n `21`; unknown avg `-0.0158` n `1256`
- 4h: commodity avg `0.0336` n `13`; crypto_alt avg `0.5426` n `240`; crypto_major avg `0.3485` n `8`; equity avg `0.0209` n `170`; fx avg `0.0048` n `6`; index avg `0.0061` n `27`; metal avg `-0.0033` n `21`; unknown avg `4.7709` n `1100`
- 24h: commodity avg `-0.049` n `13`; crypto_alt avg `2.0639` n `240`; crypto_major avg `2.6113` n `8`; equity avg `0.3911` n `170`; fx avg `0.0076` n `6`; index avg `0.0217` n `27`; metal avg `0.039` n `21`; unknown avg `10.5283` n `941`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1109`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0717`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0671`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0619`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
