# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T03:52:43.187385+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0096` n `13`; crypto_alt avg `-0.0432` n `240`; crypto_major avg `0.0005` n `8`; equity avg `-0.004` n `206`; fx avg `-0.0034` n `6`; index avg `-0.0006` n `27`; metal avg `0.0029` n `21`; unknown avg `0.1818` n `1271`
- 1h: commodity avg `-0.0103` n `13`; crypto_alt avg `0.1491` n `240`; crypto_major avg `0.2718` n `8`; equity avg `0.0725` n `206`; fx avg `-0.0127` n `6`; index avg `-0.0005` n `27`; metal avg `0.0091` n `21`; unknown avg `1.9249` n `1251`
- 4h: commodity avg `-0.0338` n `13`; crypto_alt avg `-0.2344` n `240`; crypto_major avg `-0.1064` n `8`; equity avg `0.0678` n `206`; fx avg `-0.0637` n `6`; index avg `0.0003` n `27`; metal avg `0.0246` n `21`; unknown avg `0.1934` n `1227`
- 24h: commodity avg `-0.0831` n `13`; crypto_alt avg `-1.1162` n `240`; crypto_major avg `-0.2595` n `8`; equity avg `0.5322` n `203`; fx avg `-0.0488` n `6`; index avg `-0.0045` n `27`; metal avg `0.0345` n `21`; unknown avg `-0.0605` n `1037`

## Correlations

- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1188`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0939`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
