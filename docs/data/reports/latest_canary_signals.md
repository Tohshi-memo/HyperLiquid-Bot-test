# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T07:07:28.266695+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0002` n `13`; crypto_alt avg `0.1337` n `240`; crypto_major avg `0.1981` n `8`; equity avg `0.0312` n `206`; fx avg `0.0` n `6`; index avg `-0.0001` n `27`; metal avg `-0.0026` n `21`; unknown avg `0.5169` n `1349`
- 1h: commodity avg `0.0014` n `13`; crypto_alt avg `0.4437` n `240`; crypto_major avg `0.3636` n `8`; equity avg `0.1137` n `206`; fx avg `-0.0001` n `6`; index avg `0.0027` n `27`; metal avg `-0.0035` n `21`; unknown avg `1.1707` n `1347`
- 4h: commodity avg `0.0` n `13`; crypto_alt avg `0.5218` n `240`; crypto_major avg `0.4821` n `8`; equity avg `0.1827` n `206`; fx avg `0.0125` n `6`; index avg `0.0088` n `27`; metal avg `0.0165` n `21`; unknown avg `136.2799` n `1199`
- 24h: commodity avg `-0.0865` n `13`; crypto_alt avg `-0.2931` n `240`; crypto_major avg `0.633` n `8`; equity avg `0.5146` n `203`; fx avg `-0.0171` n `6`; index avg `0.0039` n `27`; metal avg `0.0545` n `21`; unknown avg `160.2772` n `1017`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0945`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0774`, n `668`, weak_sample_signal
