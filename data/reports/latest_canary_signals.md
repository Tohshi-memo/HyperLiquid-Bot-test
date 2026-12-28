# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T04:52:34.386782+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.06` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.012` n `13`; crypto_alt avg `-0.011` n `240`; crypto_major avg `0.0216` n `8`; equity avg `-0.1466` n `206`; fx avg `0.0011` n `6`; index avg `0.0002` n `27`; metal avg `0.0564` n `21`; unknown avg `6.2209` n `1380`
- 1h: commodity avg `0.0155` n `13`; crypto_alt avg `-0.4679` n `240`; crypto_major avg `-0.4317` n `8`; equity avg `-0.454` n `206`; fx avg `0.0044` n `6`; index avg `-0.0327` n `27`; metal avg `0.1606` n `21`; unknown avg `-0.1671` n `1334`
- 4h: commodity avg `0.1588` n `13`; crypto_alt avg `-0.8656` n `240`; crypto_major avg `-0.9351` n `8`; equity avg `-0.8344` n `206`; fx avg `-0.0258` n `6`; index avg `-0.0565` n `27`; metal avg `-0.077` n `21`; unknown avg `4.3365` n `1307`
- 24h: commodity avg `-0.3521` n `13`; crypto_alt avg `-2.1539` n `240`; crypto_major avg `-1.4768` n `8`; equity avg `-1.1752` n `206`; fx avg `0.0474` n `6`; index avg `-0.0973` n `27`; metal avg `-0.2137` n `21`; unknown avg `302.8353` n `1103`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1621`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1606`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1119`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1072`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0998`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0966`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0868`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.081`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0791`, n `668`, weak_sample_signal
