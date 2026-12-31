# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T09:22:34.607821+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0304` n `13`; crypto_alt avg `-0.187` n `240`; crypto_major avg `-0.3169` n `8`; equity avg `-0.06` n `209`; fx avg `0.0186` n `6`; index avg `0.0037` n `27`; metal avg `-0.0303` n `21`; unknown avg `0.6032` n `1507`
- 1h: commodity avg `0.2631` n `13`; crypto_alt avg `-0.1417` n `240`; crypto_major avg `-0.4423` n `8`; equity avg `-0.1444` n `209`; fx avg `0.0805` n `6`; index avg `-0.0114` n `27`; metal avg `0.0305` n `21`; unknown avg `1.4865` n `1465`
- 4h: commodity avg `0.3055` n `13`; crypto_alt avg `-0.5085` n `240`; crypto_major avg `-0.7692` n `8`; equity avg `-0.55` n `209`; fx avg `0.0573` n `6`; index avg `-0.0512` n `27`; metal avg `-0.0691` n `21`; unknown avg `3.4215` n `1398`
- 24h: commodity avg `0.7407` n `13`; crypto_alt avg `1.924` n `240`; crypto_major avg `2.7618` n `8`; equity avg `-1.0502` n `209`; fx avg `-0.0341` n `6`; index avg `-0.1825` n `27`; metal avg `1.0105` n `21`; unknown avg `15.733` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1669`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1647`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1384`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1364`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1056`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0966`, n `668`, weak_sample_signal
