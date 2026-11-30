# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T21:37:33.491326+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0133` n `13`; crypto_alt avg `0.0825` n `239`; crypto_major avg `0.1659` n `8`; equity avg `-0.0702` n `168`; fx avg `-0.0029` n `6`; index avg `-0.0062` n `27`; metal avg `-0.0338` n `21`; unknown avg `1.0344` n `1265`
- 1h: commodity avg `0.0079` n `13`; crypto_alt avg `0.3513` n `239`; crypto_major avg `0.5278` n `8`; equity avg `0.0722` n `168`; fx avg `0.0053` n `6`; index avg `-0.0424` n `27`; metal avg `-0.0467` n `21`; unknown avg `165.7903` n `1215`
- 4h: commodity avg `-0.2728` n `13`; crypto_alt avg `0.1874` n `239`; crypto_major avg `-0.0727` n `8`; equity avg `0.0467` n `168`; fx avg `-0.0028` n `6`; index avg `-0.0042` n `27`; metal avg `-0.0539` n `21`; unknown avg `167.3796` n `1211`
- 24h: commodity avg `-0.3794` n `13`; crypto_alt avg `0.7818` n `239`; crypto_major avg `0.4908` n `8`; equity avg `2.5808` n `168`; fx avg `-0.2863` n `6`; index avg `0.2722` n `27`; metal avg `-0.3912` n `21`; unknown avg `260.4045` n `1013`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1104`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0729`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0721`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0571`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0511`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0478`, n `668`, weak_sample_signal
