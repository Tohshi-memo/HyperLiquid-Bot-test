# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T12:22:26.705717+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.43` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0092` n `13`; crypto_alt avg `-0.0119` n `240`; crypto_major avg `-0.0311` n `8`; equity avg `0.0123` n `212`; fx avg `0.0051` n `6`; index avg `0.0056` n `27`; metal avg `-0.0042` n `21`; unknown avg `0.94` n `1503`
- 1h: commodity avg `-0.0173` n `13`; crypto_alt avg `0.0953` n `240`; crypto_major avg `-0.0718` n `8`; equity avg `0.0496` n `212`; fx avg `0.0045` n `6`; index avg `0.0138` n `27`; metal avg `-0.0077` n `21`; unknown avg `0.9626` n `1463`
- 4h: commodity avg `-0.0725` n `13`; crypto_alt avg `0.7451` n `240`; crypto_major avg `0.592` n `8`; equity avg `-0.012` n `212`; fx avg `-0.0015` n `6`; index avg `0.0103` n `27`; metal avg `0.0106` n `21`; unknown avg `0.864` n `1449`
- 24h: commodity avg `0.0229` n `13`; crypto_alt avg `-0.6572` n `240`; crypto_major avg `-1.2214` n `8`; equity avg `-0.3395` n `212`; fx avg `-0.0574` n `6`; index avg `-0.0364` n `27`; metal avg `0.2311` n `21`; unknown avg `0.0055` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1491`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1341`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1312`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.129`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1192`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1151`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0949`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
