# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T19:37:27.195971+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0264` n `13`; crypto_alt avg `-0.2272` n `239`; crypto_major avg `-0.135` n `8`; equity avg `0.051` n `168`; fx avg `-0.0058` n `6`; index avg `0.0021` n `27`; metal avg `-0.0043` n `21`; unknown avg `1.2966` n `1267`
- 1h: commodity avg `-0.2204` n `13`; crypto_alt avg `-0.2901` n `239`; crypto_major avg `-0.2711` n `8`; equity avg `-0.0164` n `168`; fx avg `0.0064` n `6`; index avg `-0.0012` n `27`; metal avg `-0.0235` n `21`; unknown avg `1.7465` n `1265`
- 4h: commodity avg `-0.5842` n `13`; crypto_alt avg `0.1535` n `239`; crypto_major avg `-0.365` n `8`; equity avg `0.7486` n `168`; fx avg `-0.011` n `6`; index avg `0.0653` n `27`; metal avg `-0.0462` n `21`; unknown avg `1.1049` n `1251`
- 24h: commodity avg `-0.5242` n `13`; crypto_alt avg `-1.3422` n `239`; crypto_major avg `-2.0344` n `8`; equity avg `1.7368` n `168`; fx avg `-0.2541` n `6`; index avg `0.2397` n `27`; metal avg `-0.4493` n `21`; unknown avg `182.5932` n `1025`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1063`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0839`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0772`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0748`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0721`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0652`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0469`, n `668`, weak_sample_signal
