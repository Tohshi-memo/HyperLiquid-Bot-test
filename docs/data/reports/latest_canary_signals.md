# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T06:52:32.502436+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0013` n `13`; crypto_alt avg `-0.0167` n `240`; crypto_major avg `-0.0031` n `8`; equity avg `0.0241` n `206`; fx avg `-0.0009` n `6`; index avg `0.0012` n `27`; metal avg `-0.002` n `21`; unknown avg `-0.1897` n `1373`
- 1h: commodity avg `0.0023` n `13`; crypto_alt avg `0.3193` n `240`; crypto_major avg `0.1936` n `8`; equity avg `0.115` n `206`; fx avg `-0.0014` n `6`; index avg `0.0079` n `27`; metal avg `0.0015` n `21`; unknown avg `220.6958` n `1335`
- 4h: commodity avg `-0.0044` n `13`; crypto_alt avg `0.479` n `240`; crypto_major avg `0.3554` n `8`; equity avg `0.1577` n `206`; fx avg `0.0109` n `6`; index avg `0.0058` n `27`; metal avg `0.0239` n `21`; unknown avg `136.988` n `1199`
- 24h: commodity avg `-0.085` n `13`; crypto_alt avg `-0.4903` n `240`; crypto_major avg `0.3834` n `8`; equity avg `0.4707` n `203`; fx avg `-0.0164` n `6`; index avg `0.0065` n `27`; metal avg `0.0562` n `21`; unknown avg `160.4649` n `1019`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0956`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0883`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
