# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T08:52:39.830471+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0516` n `13`; crypto_alt avg `-0.1966` n `240`; crypto_major avg `-0.3181` n `8`; equity avg `0.0285` n `198`; fx avg `-0.0141` n `6`; index avg `0.0021` n `27`; metal avg `-0.0043` n `21`; unknown avg `0.3311` n `1362`
- 1h: commodity avg `-0.0759` n `13`; crypto_alt avg `0.516` n `240`; crypto_major avg `0.5678` n `8`; equity avg `0.0926` n `198`; fx avg `-0.0358` n `6`; index avg `-0.0194` n `27`; metal avg `-0.0052` n `21`; unknown avg `1.3422` n `1304`
- 4h: commodity avg `-0.1333` n `13`; crypto_alt avg `1.4527` n `240`; crypto_major avg `1.4364` n `8`; equity avg `0.4632` n `198`; fx avg `-0.007` n `6`; index avg `0.0008` n `27`; metal avg `0.172` n `21`; unknown avg `11.2335` n `1260`
- 24h: commodity avg `-0.5424` n `13`; crypto_alt avg `1.9114` n `240`; crypto_major avg `2.1206` n `8`; equity avg `1.9952` n `197`; fx avg `-0.0542` n `6`; index avg `0.1053` n `27`; metal avg `0.7283` n `21`; unknown avg `26.9766` n `1073`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1367`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1213`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1039`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1004`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
