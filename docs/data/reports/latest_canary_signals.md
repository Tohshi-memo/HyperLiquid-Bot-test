# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T09:07:36.827191+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0013` n `13`; crypto_alt avg `-0.0592` n `240`; crypto_major avg `-0.2101` n `8`; equity avg `-0.0348` n `206`; fx avg `-0.002` n `6`; index avg `-0.0031` n `27`; metal avg `-0.003` n `21`; unknown avg `0.0778` n `1347`
- 1h: commodity avg `0.0061` n `13`; crypto_alt avg `0.1907` n `240`; crypto_major avg `0.0703` n `8`; equity avg `-0.0391` n `206`; fx avg `0.0064` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0072` n `21`; unknown avg `0.6406` n `1349`
- 4h: commodity avg `0.0218` n `13`; crypto_alt avg `0.756` n `240`; crypto_major avg `0.5877` n `8`; equity avg `0.0743` n `206`; fx avg `0.0244` n `6`; index avg `0.0074` n `27`; metal avg `0.0155` n `21`; unknown avg `2.0471` n `1281`
- 24h: commodity avg `-0.0314` n `13`; crypto_alt avg `0.1048` n `240`; crypto_major avg `0.5331` n `8`; equity avg `0.428` n `203`; fx avg `-0.0168` n `6`; index avg `0.0035` n `27`; metal avg `0.0469` n `21`; unknown avg `155.9103` n `1047`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0917`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0841`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0794`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0785`, n `668`, weak_sample_signal
