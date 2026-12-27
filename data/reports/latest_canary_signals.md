# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T22:37:34.240137+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.
- 4h_index_leads_crypto: score `1.162` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0577` n `13`; crypto_alt avg `-0.6475` n `240`; crypto_major avg `-0.6205` n `8`; equity avg `-0.0884` n `206`; fx avg `0.0005` n `6`; index avg `-0.0074` n `27`; metal avg `-0.0336` n `21`; unknown avg `1.1401` n `1365`
- 1h: commodity avg `-0.0549` n `13`; crypto_alt avg `-0.453` n `240`; crypto_major avg `-0.1376` n `8`; equity avg `-0.0264` n `206`; fx avg `-0.0127` n `6`; index avg `0.0041` n `27`; metal avg `-0.0296` n `21`; unknown avg `183.8049` n `1317`
- 4h: commodity avg `-0.0754` n `13`; crypto_alt avg `-1.3835` n `240`; crypto_major avg `-1.1362` n `8`; equity avg `0.0388` n `206`; fx avg `0.0144` n `6`; index avg `0.0258` n `27`; metal avg `-0.0545` n `21`; unknown avg `3.0094` n `1199`
- 24h: commodity avg `-0.1401` n `13`; crypto_alt avg `-0.6863` n `240`; crypto_major avg `0.1886` n `8`; equity avg `0.2936` n `206`; fx avg `-0.0215` n `6`; index avg `0.0474` n `27`; metal avg `0.0514` n `21`; unknown avg `171.3516` n `1007`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1185`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1003`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0932`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0896`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0858`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0842`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0831`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
