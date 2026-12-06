# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T08:22:38.097352+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0016` n `13`; crypto_alt avg `0.0263` n `240`; crypto_major avg `-0.2224` n `8`; equity avg `-0.0254` n `169`; fx avg `0.0019` n `6`; index avg `-0.0025` n `27`; metal avg `-0.0033` n `21`; unknown avg `0.0644` n `1229`
- 1h: commodity avg `0.0234` n `13`; crypto_alt avg `0.3896` n `240`; crypto_major avg `0.5219` n `8`; equity avg `0.0699` n `169`; fx avg `-0.0026` n `6`; index avg `0.011` n `27`; metal avg `0.008` n `21`; unknown avg `132.7851` n `1215`
- 4h: commodity avg `0.0022` n `13`; crypto_alt avg `0.1794` n `240`; crypto_major avg `-0.3844` n `8`; equity avg `-0.1282` n `169`; fx avg `0.0106` n `6`; index avg `-0.0212` n `27`; metal avg `0.0139` n `21`; unknown avg `-0.0636` n `1187`
- 24h: commodity avg `0.0864` n `13`; crypto_alt avg `-0.1788` n `240`; crypto_major avg `-0.4959` n `8`; equity avg `-0.1601` n `169`; fx avg `0.0639` n `6`; index avg `-0.0917` n `27`; metal avg `0.0009` n `21`; unknown avg `251.8618` n `1039`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1363`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1107`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1071`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1017`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0969`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0738`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
