# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T21:52:44.820427+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0019` n `13`; crypto_alt avg `0.241` n `240`; crypto_major avg `0.2953` n `8`; equity avg `0.0277` n `170`; fx avg `0.007` n `6`; index avg `0.0036` n `27`; metal avg `0.016` n `21`; unknown avg `0.8831` n `1275`
- 1h: commodity avg `-0.0135` n `13`; crypto_alt avg `0.2266` n `240`; crypto_major avg `0.4846` n `8`; equity avg `0.3387` n `170`; fx avg `0.0015` n `6`; index avg `0.0091` n `27`; metal avg `0.0707` n `21`; unknown avg `20.2207` n `1089`
- 4h: commodity avg `-0.0978` n `13`; crypto_alt avg `0.178` n `240`; crypto_major avg `0.5001` n `8`; equity avg `0.7969` n `170`; fx avg `0.0034` n `6`; index avg `0.0308` n `27`; metal avg `0.063` n `21`; unknown avg `22.7447` n `1077`
- 24h: commodity avg `-0.009` n `13`; crypto_alt avg `0.305` n `240`; crypto_major avg `0.321` n `8`; equity avg `2.0439` n `170`; fx avg `-0.0451` n `6`; index avg `0.1332` n `27`; metal avg `-0.1774` n `21`; unknown avg `22.1453` n `971`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1084`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0829`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0828`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0771`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0708`, n `668`, weak_sample_signal
