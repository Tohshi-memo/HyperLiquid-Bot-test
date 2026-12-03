# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T01:22:24.643109+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1709` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0457` n `13`; crypto_alt avg `-0.1765` n `240`; crypto_major avg `-0.0579` n `8`; equity avg `0.1553` n `168`; fx avg `-0.023` n `6`; index avg `0.0147` n `27`; metal avg `0.0335` n `21`; unknown avg `0.165` n `1267`
- 1h: commodity avg `-0.0177` n `13`; crypto_alt avg `0.1405` n `240`; crypto_major avg `0.0441` n `8`; equity avg `0.464` n `168`; fx avg `-0.0536` n `6`; index avg `0.0585` n `27`; metal avg `0.066` n `21`; unknown avg `3.5913` n `1251`
- 4h: commodity avg `-0.054` n `13`; crypto_alt avg `-0.7359` n `240`; crypto_major avg `-1.1211` n `8`; equity avg `0.2342` n `168`; fx avg `-0.0905` n `6`; index avg `0.0498` n `27`; metal avg `-0.0862` n `21`; unknown avg `30.9211` n `1169`
- 24h: commodity avg `0.0458` n `13`; crypto_alt avg `-0.3925` n `240`; crypto_major avg `-1.3575` n `8`; equity avg `0.1287` n `168`; fx avg `-0.1285` n `6`; index avg `-0.0734` n `27`; metal avg `0.9032` n `21`; unknown avg `233.0484` n `984`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0575`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0524`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0508`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0487`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0439`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0423`, n `668`, weak_sample_signal
