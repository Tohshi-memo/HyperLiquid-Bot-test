# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T12:37:31.212601+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.37` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0086` n `13`; crypto_alt avg `0.0901` n `240`; crypto_major avg `-0.0373` n `8`; equity avg `-0.0011` n `212`; fx avg `-0.0011` n `6`; index avg `-0.0024` n `27`; metal avg `-0.007` n `21`; unknown avg `0.4708` n `1503`
- 1h: commodity avg `-0.0201` n `13`; crypto_alt avg `0.1577` n `240`; crypto_major avg `-0.0217` n `8`; equity avg `0.05` n `212`; fx avg `0.0088` n `6`; index avg `0.0102` n `27`; metal avg `-0.0117` n `21`; unknown avg `0.5868` n `1465`
- 4h: commodity avg `-0.0741` n `13`; crypto_alt avg `0.9049` n `240`; crypto_major avg `0.5488` n `8`; equity avg `-0.0083` n `212`; fx avg `-0.0047` n `6`; index avg `0.0111` n `27`; metal avg `0.0022` n `21`; unknown avg `1.0776` n `1451`
- 24h: commodity avg `-0.0572` n `13`; crypto_alt avg `-0.8632` n `240`; crypto_major avg `-1.7957` n `8`; equity avg `-0.5088` n `212`; fx avg `-0.0441` n `6`; index avg `-0.0578` n `27`; metal avg `0.1899` n `21`; unknown avg `-0.0475` n `1060`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1489`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1346`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1311`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1287`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1186`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.118`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1144`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0942`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
