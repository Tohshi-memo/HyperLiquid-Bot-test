# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T05:07:32.593128+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.69` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0024` n `13`; crypto_alt avg `-0.0418` n `240`; crypto_major avg `-0.0124` n `8`; equity avg `0.0061` n `212`; fx avg `-0.0005` n `6`; index avg `0.0053` n `27`; metal avg `0.0041` n `21`; unknown avg `6.6836` n `1479`
- 1h: commodity avg `-0.0021` n `13`; crypto_alt avg `-0.2384` n `240`; crypto_major avg `-0.1422` n `8`; equity avg `0.0471` n `212`; fx avg `-0.0109` n `6`; index avg `0.0092` n `27`; metal avg `0.0154` n `21`; unknown avg `3.1081` n `1483`
- 4h: commodity avg `-0.0328` n `13`; crypto_alt avg `0.0866` n `240`; crypto_major avg `-0.0064` n `8`; equity avg `0.2771` n `212`; fx avg `0.0137` n `6`; index avg `0.0357` n `27`; metal avg `0.0033` n `21`; unknown avg `2.233` n `1461`
- 24h: commodity avg `0.3447` n `13`; crypto_alt avg `-2.6368` n `240`; crypto_major avg `-2.6576` n `8`; equity avg `-1.1891` n `212`; fx avg `-0.0054` n `6`; index avg `-0.1251` n `27`; metal avg `-0.1451` n `21`; unknown avg `0.7178` n `1069`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1452`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1415`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1403`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.131`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1249`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1163`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0909`, n `668`, weak_sample_signal
