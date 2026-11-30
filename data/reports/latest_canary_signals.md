# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T22:52:26.481112+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.085` n `13`; crypto_alt avg `0.1233` n `239`; crypto_major avg `0.2669` n `8`; equity avg `-0.106` n `168`; fx avg `-0.0022` n `6`; index avg `-0.0116` n `27`; metal avg `-0.0011` n `21`; unknown avg `-0.0206` n `1267`
- 1h: commodity avg `-0.0413` n `13`; crypto_alt avg `0.6241` n `239`; crypto_major avg `0.7568` n `8`; equity avg `0.0246` n `168`; fx avg `0.0096` n `6`; index avg `0.001` n `27`; metal avg `0.0054` n `21`; unknown avg `2.5126` n `1253`
- 4h: commodity avg `-0.0775` n `13`; crypto_alt avg `0.9792` n `239`; crypto_major avg `1.3622` n `8`; equity avg `0.0205` n `168`; fx avg `0.0072` n `6`; index avg `-0.0459` n `27`; metal avg `-0.0679` n `21`; unknown avg `168.5159` n `1205`
- 24h: commodity avg `-0.4603` n `13`; crypto_alt avg `2.1105` n `239`; crypto_major avg `1.9747` n `8`; equity avg `2.9059` n `168`; fx avg `-0.2779` n `6`; index avg `0.2865` n `27`; metal avg `-0.3601` n `21`; unknown avg `104.073` n `1041`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1043`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0734`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0667`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0631`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0612`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0527`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0432`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.043`, n `668`, weak_sample_signal
