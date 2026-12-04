# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T08:07:32.742235+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3347` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0128` n `13`; crypto_alt avg `0.0968` n `240`; crypto_major avg `-0.1358` n `8`; equity avg `0.0045` n `169`; fx avg `0.0228` n `6`; index avg `0.0033` n `27`; metal avg `0.043` n `21`; unknown avg `0.3926` n `1225`
- 1h: commodity avg `-0.1334` n `13`; crypto_alt avg `-0.6758` n `240`; crypto_major avg `-0.7393` n `8`; equity avg `-0.4778` n `169`; fx avg `0.0276` n `6`; index avg `-0.0443` n `27`; metal avg `0.014` n `21`; unknown avg `-0.295` n `1229`
- 4h: commodity avg `-0.1523` n `13`; crypto_alt avg `-1.1578` n `240`; crypto_major avg `-1.4579` n `8`; equity avg `-1.2141` n `169`; fx avg `0.0978` n `6`; index avg `-0.1232` n `27`; metal avg `-0.473` n `21`; unknown avg `-0.0618` n `1191`
- 24h: commodity avg `-0.5351` n `13`; crypto_alt avg `-1.9669` n `240`; crypto_major avg `-3.081` n `8`; equity avg `-2.6154` n `169`; fx avg `-0.0054` n `6`; index avg `-0.3557` n `27`; metal avg `-0.8661` n `21`; unknown avg `382.4829` n `980`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1077`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0879`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0833`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.08`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0792`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0788`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0676`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0619`, n `668`, weak_sample_signal
