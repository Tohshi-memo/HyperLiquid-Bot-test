# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T09:22:33.419283+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.046` n `13`; crypto_alt avg `-0.0549` n `240`; crypto_major avg `-0.1785` n `8`; equity avg `0.1561` n `170`; fx avg `0.011` n `6`; index avg `0.0086` n `27`; metal avg `0.0383` n `21`; unknown avg `-0.0388` n `1280`
- 1h: commodity avg `0.0304` n `13`; crypto_alt avg `0.1757` n `240`; crypto_major avg `-0.4463` n `8`; equity avg `0.5446` n `170`; fx avg `0.0343` n `6`; index avg `0.0468` n `27`; metal avg `0.0986` n `21`; unknown avg `-0.063` n `1262`
- 4h: commodity avg `-0.0938` n `13`; crypto_alt avg `0.3274` n `240`; crypto_major avg `0.1904` n `8`; equity avg `0.9492` n `170`; fx avg `0.0142` n `6`; index avg `0.1069` n `27`; metal avg `0.1081` n `21`; unknown avg `0.1689` n `1152`
- 24h: commodity avg `1.0634` n `13`; crypto_alt avg `2.8144` n `240`; crypto_major avg `2.1647` n `8`; equity avg `4.0952` n `170`; fx avg `-0.1575` n `6`; index avg `0.3496` n `27`; metal avg `0.6318` n `21`; unknown avg `2.1181` n `1097`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0627`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0611`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0563`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0505`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0439`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0432`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0427`, n `668`, weak_sample_signal
