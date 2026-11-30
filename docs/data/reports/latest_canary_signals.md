# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T21:22:27.049321+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0211` n `13`; crypto_alt avg `-0.2818` n `239`; crypto_major avg `-0.3479` n `8`; equity avg `0.0639` n `168`; fx avg `-0.0068` n `6`; index avg `0.0065` n `27`; metal avg `0.0169` n `21`; unknown avg `-0.192` n `1239`
- 1h: commodity avg `0.0085` n `13`; crypto_alt avg `0.5928` n `239`; crypto_major avg `0.7103` n `8`; equity avg `0.2011` n `168`; fx avg `-0.0187` n `6`; index avg `-0.0274` n `27`; metal avg `-0.0177` n `21`; unknown avg `166.0983` n `1217`
- 4h: commodity avg `-0.2753` n `13`; crypto_alt avg `-0.2012` n `239`; crypto_major avg `-0.3936` n `8`; equity avg `-0.0444` n `168`; fx avg `-0.0031` n `6`; index avg `-0.0138` n `27`; metal avg `-0.0607` n `21`; unknown avg `165.332` n `1213`
- 24h: commodity avg `-0.3907` n `13`; crypto_alt avg `0.0792` n `239`; crypto_major avg `-0.371` n `8`; equity avg `2.4035` n `168`; fx avg `-0.2777` n `6`; index avg `0.2597` n `27`; metal avg `-0.432` n `21`; unknown avg `60.6474` n `1013`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1107`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.064`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0605`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0505`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0501`, n `668`, weak_sample_signal
