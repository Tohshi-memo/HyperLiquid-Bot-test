# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T08:52:27.553087+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `0.0011` n `13`; crypto_alt avg `0.0131` n `240`; crypto_major avg `-0.0189` n `8`; equity avg `0.0236` n `169`; fx avg `0.0005` n `6`; index avg `0.002` n `27`; metal avg `-0.0032` n `21`; unknown avg `0.3153` n `1276`
- 1h: commodity avg `-0.0058` n `13`; crypto_alt avg `-0.2131` n `240`; crypto_major avg `-0.4679` n `8`; equity avg `-0.0069` n `169`; fx avg `0.0018` n `6`; index avg `0.0005` n `27`; metal avg `0.001` n `21`; unknown avg `163.229` n `1228`
- 4h: commodity avg `-0.0147` n `13`; crypto_alt avg `0.3263` n `240`; crypto_major avg `0.48` n `8`; equity avg `0.3927` n `169`; fx avg `-0.0022` n `6`; index avg `0.0414` n `27`; metal avg `0.0114` n `21`; unknown avg `0.3143` n `1194`
- 24h: commodity avg `0.1893` n `13`; crypto_alt avg `0.7089` n `240`; crypto_major avg `1.422` n `8`; equity avg `0.7525` n `169`; fx avg `0.0102` n `6`; index avg `0.0538` n `27`; metal avg `0.0558` n `21`; unknown avg `113.2066` n `1087`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1526`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1435`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1085`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1077`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1016`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0944`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0922`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.088`, n `668`, weak_sample_signal
