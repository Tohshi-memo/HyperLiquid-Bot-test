# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T04:22:37.514636+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.91` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.3328` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0296` n `13`; crypto_alt avg `-0.5524` n `240`; crypto_major avg `-0.4436` n `8`; equity avg `-0.1569` n `206`; fx avg `-0.0036` n `6`; index avg `-0.0198` n `27`; metal avg `0.0087` n `21`; unknown avg `0.4763` n `1378`
- 1h: commodity avg `0.0506` n `13`; crypto_alt avg `-0.5015` n `240`; crypto_major avg `-0.4463` n `8`; equity avg `-0.1587` n `206`; fx avg `-0.0178` n `6`; index avg `-0.0111` n `27`; metal avg `-0.0121` n `21`; unknown avg `0.3401` n `1332`
- 4h: commodity avg `0.1081` n `13`; crypto_alt avg `-1.3772` n `240`; crypto_major avg `-1.3755` n `8`; equity avg `-0.672` n `206`; fx avg `-0.0469` n `6`; index avg `-0.0427` n `27`; metal avg `-0.2368` n `21`; unknown avg `1.1392` n `1303`
- 24h: commodity avg `-0.3656` n `13`; crypto_alt avg `-2.4622` n `240`; crypto_major avg `-1.8515` n `8`; equity avg `-0.9601` n `206`; fx avg `0.0255` n `6`; index avg `-0.0864` n `27`; metal avg `-0.3607` n `21`; unknown avg `157.1014` n `1103`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.156`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1559`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1135`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1087`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0958`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0921`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0872`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
