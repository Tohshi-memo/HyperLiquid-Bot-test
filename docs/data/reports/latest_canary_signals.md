# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T13:37:41.997147+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `0.0072` n `13`; crypto_alt avg `-0.6065` n `240`; crypto_major avg `-0.7917` n `8`; equity avg `-0.136` n `206`; fx avg `-0.013` n `6`; index avg `-0.0086` n `27`; metal avg `-0.0085` n `21`; unknown avg `11.0674` n `1373`
- 1h: commodity avg `-0.0014` n `13`; crypto_alt avg `-0.579` n `240`; crypto_major avg `-0.7133` n `8`; equity avg `-0.1431` n `206`; fx avg `-0.0139` n `6`; index avg `-0.0106` n `27`; metal avg `-0.0054` n `21`; unknown avg `8.3549` n `1349`
- 4h: commodity avg `0.0102` n `13`; crypto_alt avg `-0.6676` n `240`; crypto_major avg `-0.7364` n `8`; equity avg `-0.0846` n `206`; fx avg `-0.0037` n `6`; index avg `0.0007` n `27`; metal avg `0.0041` n `21`; unknown avg `9.4004` n `1329`
- 24h: commodity avg `-0.0386` n `13`; crypto_alt avg `-0.6052` n `240`; crypto_major avg `-0.6705` n `8`; equity avg `0.3323` n `203`; fx avg `-0.0278` n `6`; index avg `0.0018` n `27`; metal avg `0.0416` n `21`; unknown avg `152.9122` n `1053`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1159`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0915`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
