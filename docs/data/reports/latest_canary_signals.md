# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T23:37:26.196990+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0234` n `13`; crypto_alt avg `0.0241` n `240`; crypto_major avg `-0.0165` n `8`; equity avg `-0.0447` n `212`; fx avg `0.0044` n `6`; index avg `-0.0016` n `27`; metal avg `-0.0089` n `21`; unknown avg `0.019` n `1503`
- 1h: commodity avg `0.095` n `13`; crypto_alt avg `-0.2828` n `240`; crypto_major avg `-0.5834` n `8`; equity avg `-0.0496` n `212`; fx avg `0.009` n `6`; index avg `-0.0056` n `27`; metal avg `-0.0191` n `21`; unknown avg `0.6375` n `1476`
- 4h: commodity avg `0.0865` n `13`; crypto_alt avg `0.3325` n `240`; crypto_major avg `0.0171` n `8`; equity avg `0.3626` n `212`; fx avg `0.0098` n `6`; index avg `0.0447` n `27`; metal avg `-0.0468` n `21`; unknown avg `0.1311` n `1202`
- 24h: commodity avg `0.9655` n `13`; crypto_alt avg `-0.6384` n `240`; crypto_major avg `-0.1639` n `8`; equity avg `-1.1793` n `212`; fx avg `-0.1135` n `6`; index avg `-0.1313` n `27`; metal avg `1.2948` n `21`; unknown avg `1.9949` n `1125`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1417`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1378`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1352`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1297`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1136`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1074`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0933`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal
