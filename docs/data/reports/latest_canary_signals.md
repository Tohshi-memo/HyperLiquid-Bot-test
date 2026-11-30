# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T22:26:12.646670+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0866` n `13`; crypto_alt avg `0.2035` n `239`; crypto_major avg `0.2426` n `8`; equity avg `-0.011` n `168`; fx avg `0.0152` n `6`; index avg `-0.0055` n `27`; metal avg `0.0109` n `21`; unknown avg `-0.0112` n `1263`
- 1h: commodity avg `-0.0883` n `13`; crypto_alt avg `0.8769` n `239`; crypto_major avg `1.0588` n `8`; equity avg `0.0667` n `168`; fx avg `0.0191` n `6`; index avg `-0.0001` n `27`; metal avg `-0.0213` n `21`; unknown avg `2.5287` n `1251`
- 4h: commodity avg `-0.2372` n `13`; crypto_alt avg `1.0531` n `239`; crypto_major avg `1.2026` n `8`; equity avg `0.0415` n `168`; fx avg `0.008` n `6`; index avg `-0.0546` n `27`; metal avg `-0.1014` n `21`; unknown avg `168.0523` n `1205`
- 24h: commodity avg `-0.4441` n `13`; crypto_alt avg `1.6321` n `239`; crypto_major avg `1.3901` n `8`; equity avg `2.8687` n `168`; fx avg `-0.2836` n `6`; index avg `0.2801` n `27`; metal avg `-0.3732` n `21`; unknown avg `56.5205` n `1027`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0826`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0735`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0723`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0663`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0535`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0512`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0458`, n `668`, weak_sample_signal
