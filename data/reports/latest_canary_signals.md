# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T09:37:30.650000+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0225` n `13`; crypto_alt avg `-0.1455` n `240`; crypto_major avg `0.0475` n `8`; equity avg `0.1861` n `170`; fx avg `-0.0116` n `6`; index avg `0.0138` n `27`; metal avg `0.0228` n `21`; unknown avg `-0.058` n `1285`
- 1h: commodity avg `-0.0071` n `13`; crypto_alt avg `-0.3957` n `240`; crypto_major avg `-0.192` n `8`; equity avg `0.338` n `170`; fx avg `0.0259` n `6`; index avg `0.0354` n `27`; metal avg `0.0482` n `21`; unknown avg `-0.2393` n `1241`
- 4h: commodity avg `-0.2068` n `13`; crypto_alt avg `-0.7628` n `240`; crypto_major avg `-0.5255` n `8`; equity avg `0.4613` n `170`; fx avg `-0.007` n `6`; index avg `0.0335` n `27`; metal avg `-0.1057` n `21`; unknown avg `-0.1057` n `1023`
- 24h: commodity avg `-0.1814` n `13`; crypto_alt avg `-2.966` n `240`; crypto_major avg `-2.3166` n `8`; equity avg `1.3762` n `170`; fx avg `-0.1373` n `6`; index avg `0.1113` n `27`; metal avg `-0.0391` n `21`; unknown avg `0.993` n `877`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.116`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0679`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0637`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0592`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.059`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0577`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0573`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0558`, n `668`, weak_sample_signal
