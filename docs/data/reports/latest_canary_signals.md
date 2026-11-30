# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T21:52:26.669481+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0125` n `13`; crypto_alt avg `0.2279` n `239`; crypto_major avg `0.3122` n `8`; equity avg `0.0303` n `168`; fx avg `0.0092` n `6`; index avg `-0.0035` n `27`; metal avg `0.0011` n `21`; unknown avg `8.9118` n `1267`
- 1h: commodity avg `0.0338` n `13`; crypto_alt avg `0.41` n `239`; crypto_major avg `0.6283` n `8`; equity avg `-0.2037` n `168`; fx avg `0.0016` n `6`; index avg `-0.069` n `27`; metal avg `-0.0796` n `21`; unknown avg `165.9331` n `1217`
- 4h: commodity avg `-0.2324` n `13`; crypto_alt avg `0.3978` n `239`; crypto_major avg `0.3365` n `8`; equity avg `-0.0166` n `168`; fx avg `0.0094` n `6`; index avg `-0.0393` n `27`; metal avg `-0.1138` n `21`; unknown avg `166.7127` n `1211`
- 24h: commodity avg `-0.3708` n `13`; crypto_alt avg `0.9611` n `239`; crypto_major avg `0.7252` n `8`; equity avg `2.4883` n `168`; fx avg `-0.2784` n `6`; index avg `0.2568` n `27`; metal avg `-0.3814` n `21`; unknown avg `69.0235` n `1013`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0724`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0568`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0516`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0475`, n `668`, weak_sample_signal
