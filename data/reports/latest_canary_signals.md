# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T05:22:24.788099+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.5` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0036` n `13`; crypto_alt avg `0.021` n `240`; crypto_major avg `0.0255` n `8`; equity avg `0.0033` n `212`; fx avg `-0.0015` n `6`; index avg `-0.0003` n `27`; metal avg `-0.0003` n `21`; unknown avg `4.8207` n `1503`
- 1h: commodity avg `-0.0107` n `13`; crypto_alt avg `-0.1804` n `240`; crypto_major avg `-0.0742` n `8`; equity avg `0.0659` n `212`; fx avg `-0.0068` n `6`; index avg `0.0123` n `27`; metal avg `0.0123` n `21`; unknown avg `-0.0691` n `1479`
- 4h: commodity avg `-0.0363` n `13`; crypto_alt avg `0.1756` n `240`; crypto_major avg `0.1645` n `8`; equity avg `0.2866` n `212`; fx avg `0.0111` n `6`; index avg `0.0393` n `27`; metal avg `0.0133` n `21`; unknown avg `1.8785` n `1459`
- 24h: commodity avg `0.3651` n `13`; crypto_alt avg `-2.4206` n `240`; crypto_major avg `-2.5353` n `8`; equity avg `-1.0265` n `212`; fx avg `-0.0046` n `6`; index avg `-0.1104` n `27`; metal avg `-0.0362` n `21`; unknown avg `0.1334` n `1067`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1435`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1415`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1387`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1294`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1249`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1165`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.091`, n `668`, weak_sample_signal
