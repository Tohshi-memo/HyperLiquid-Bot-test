# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T11:22:35.971011+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0011` n `13`; crypto_alt avg `-0.1671` n `240`; crypto_major avg `-0.1925` n `8`; equity avg `-0.0125` n `198`; fx avg `-0.0033` n `6`; index avg `-0.002` n `27`; metal avg `0.0022` n `21`; unknown avg `-0.2122` n `1376`
- 1h: commodity avg `0.0084` n `13`; crypto_alt avg `0.1374` n `240`; crypto_major avg `0.4249` n `8`; equity avg `0.0507` n `198`; fx avg `-0.0042` n `6`; index avg `0.0013` n `27`; metal avg `0.0076` n `21`; unknown avg `3.0172` n `1356`
- 4h: commodity avg `-0.0402` n `13`; crypto_alt avg `-0.3568` n `240`; crypto_major avg `0.3232` n `8`; equity avg `0.0708` n `198`; fx avg `-0.0015` n `6`; index avg `0.0046` n `27`; metal avg `0.0197` n `21`; unknown avg `135.5422` n `1278`
- 24h: commodity avg `0.0616` n `13`; crypto_alt avg `-1.4996` n `240`; crypto_major avg `-1.8625` n `8`; equity avg `-0.2122` n `198`; fx avg `0.0151` n `6`; index avg `-0.0231` n `27`; metal avg `0.0359` n `21`; unknown avg `163.5078` n `1044`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1173`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0817`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0816`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0716`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
