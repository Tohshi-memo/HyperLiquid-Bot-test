# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T06:22:37.599823+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0314` n `13`; crypto_alt avg `0.0251` n `240`; crypto_major avg `0.0505` n `8`; equity avg `0.0232` n `169`; fx avg `-0.0278` n `6`; index avg `-0.0003` n `27`; metal avg `-0.032` n `21`; unknown avg `0.0877` n `1277`
- 1h: commodity avg `0.095` n `13`; crypto_alt avg `0.2246` n `240`; crypto_major avg `0.5017` n `8`; equity avg `0.1451` n `169`; fx avg `-0.0014` n `6`; index avg `-0.0085` n `27`; metal avg `-0.0442` n `21`; unknown avg `0.8407` n `1221`
- 4h: commodity avg `0.2544` n `13`; crypto_alt avg `0.3991` n `240`; crypto_major avg `0.0611` n `8`; equity avg `-0.2902` n `169`; fx avg `0.027` n `6`; index avg `-0.0477` n `27`; metal avg `-0.1881` n `21`; unknown avg `-0.3618` n `1207`
- 24h: commodity avg `0.3272` n `13`; crypto_alt avg `-0.08` n `240`; crypto_major avg `-0.7266` n `8`; equity avg `-0.9252` n `169`; fx avg `-0.0411` n `6`; index avg `-0.0629` n `27`; metal avg `-0.3347` n `21`; unknown avg `751.2645` n `1022`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1585`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1317`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1121`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1102`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1057`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0859`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0855`, n `668`, weak_sample_signal
