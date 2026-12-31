# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T09:07:53.059003+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.1111` n `13`; crypto_alt avg `-0.0593` n `240`; crypto_major avg `-0.0619` n `8`; equity avg `-0.0066` n `209`; fx avg `0.0343` n `6`; index avg `0.0045` n `27`; metal avg `0.1895` n `21`; unknown avg `0.526` n `1467`
- 1h: commodity avg `0.2819` n `13`; crypto_alt avg `0.1127` n `240`; crypto_major avg `-0.034` n `8`; equity avg `0.0041` n `209`; fx avg `0.0941` n `6`; index avg `-0.0068` n `27`; metal avg `0.1399` n `21`; unknown avg `0.7427` n `1463`
- 4h: commodity avg `0.2502` n `13`; crypto_alt avg `-0.5211` n `240`; crypto_major avg `-0.556` n `8`; equity avg `-0.6559` n `209`; fx avg `0.0362` n `6`; index avg `-0.07` n `27`; metal avg `-0.149` n `21`; unknown avg `2.7784` n `1396`
- 24h: commodity avg `0.683` n `13`; crypto_alt avg `1.9394` n `240`; crypto_major avg `2.7684` n `8`; equity avg `-0.9266` n `209`; fx avg `-0.0453` n `6`; index avg `-0.183` n `27`; metal avg `0.9759` n `21`; unknown avg `15.7396` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1678`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1653`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1394`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1365`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1154`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1013`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0998`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
