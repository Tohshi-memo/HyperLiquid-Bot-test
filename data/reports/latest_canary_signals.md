# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T03:37:27.987521+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0082` n `13`; crypto_alt avg `-0.2092` n `240`; crypto_major avg `-0.2564` n `8`; equity avg `-0.1005` n `168`; fx avg `-0.0136` n `6`; index avg `-0.0306` n `27`; metal avg `0.0195` n `21`; unknown avg `-0.0339` n `1264`
- 1h: commodity avg `-0.0018` n `13`; crypto_alt avg `-0.3405` n `240`; crypto_major avg `-0.3455` n `8`; equity avg `-0.6332` n `168`; fx avg `0.0144` n `6`; index avg `-0.0774` n `27`; metal avg `0.0568` n `21`; unknown avg `0.632` n `1260`
- 4h: commodity avg `0.14` n `13`; crypto_alt avg `-0.6702` n `240`; crypto_major avg `-0.5112` n `8`; equity avg `-1.2674` n `168`; fx avg `-0.0281` n `6`; index avg `-0.0779` n `27`; metal avg `-0.2137` n `21`; unknown avg `130.8522` n `1248`
- 24h: commodity avg `1.028` n `13`; crypto_alt avg `-1.8687` n `240`; crypto_major avg `-1.8077` n `8`; equity avg `-0.0486` n `168`; fx avg `0.056` n `6`; index avg `0.0168` n `27`; metal avg `-0.2136` n `21`; unknown avg `13.2648` n `1102`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0617`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0491`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0456`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0434`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0432`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0429`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0418`, n `668`, weak_sample_signal
