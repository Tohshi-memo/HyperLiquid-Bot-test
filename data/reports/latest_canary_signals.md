# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T17:07:32.740114+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0068` n `13`; crypto_alt avg `-0.0078` n `240`; crypto_major avg `0.0642` n `8`; equity avg `-0.0359` n `206`; fx avg `0.0` n `6`; index avg `-0.0003` n `27`; metal avg `0.0033` n `21`; unknown avg `-0.7099` n `1343`
- 1h: commodity avg `0.0009` n `13`; crypto_alt avg `-0.057` n `240`; crypto_major avg `0.0101` n `8`; equity avg `-0.0574` n `203`; fx avg `0.0003` n `6`; index avg `-0.0078` n `27`; metal avg `0.0016` n `21`; unknown avg `0.3984` n `1341`
- 4h: commodity avg `0.007` n `13`; crypto_alt avg `-0.156` n `240`; crypto_major avg `0.081` n `8`; equity avg `0.0672` n `203`; fx avg `0.0208` n `6`; index avg `-0.0085` n `27`; metal avg `0.0115` n `21`; unknown avg `-0.1136` n `1325`
- 24h: commodity avg `-0.1525` n `13`; crypto_alt avg `-0.2486` n `240`; crypto_major avg `-0.3265` n `8`; equity avg `-0.0973` n `203`; fx avg `0.0498` n `6`; index avg `0.0013` n `27`; metal avg `-0.0177` n `21`; unknown avg `113.0929` n `1031`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0975`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0862`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0811`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0693`, n `668`, weak_sample_signal
