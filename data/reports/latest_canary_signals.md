# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T16:07:37.439215+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0563` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0128` n `13`; crypto_alt avg `0.2646` n `240`; crypto_major avg `0.0999` n `8`; equity avg `0.0259` n `169`; fx avg `-0.0166` n `6`; index avg `0.0166` n `27`; metal avg `0.0107` n `21`; unknown avg `0.9178` n `1243`
- 1h: commodity avg `0.2919` n `13`; crypto_alt avg `1.0849` n `240`; crypto_major avg `1.0778` n `8`; equity avg `1.014` n `169`; fx avg `-0.0058` n `6`; index avg `0.1047` n `27`; metal avg `0.0554` n `21`; unknown avg `2.3265` n `1245`
- 4h: commodity avg `-0.0486` n `13`; crypto_alt avg `-0.1494` n `240`; crypto_major avg `-1.0066` n `8`; equity avg `-0.3068` n `169`; fx avg `-0.0656` n `6`; index avg `0.0497` n `27`; metal avg `-0.4347` n `21`; unknown avg `11.3068` n `1253`
- 24h: commodity avg `-1.1658` n `13`; crypto_alt avg `-1.032` n `240`; crypto_major avg `-2.5728` n `8`; equity avg `-1.2303` n `169`; fx avg `-0.094` n `6`; index avg `-0.1459` n `27`; metal avg `-0.5918` n `21`; unknown avg `11.9614` n `996`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1927`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1315`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1231`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1102`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.107`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0884`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
