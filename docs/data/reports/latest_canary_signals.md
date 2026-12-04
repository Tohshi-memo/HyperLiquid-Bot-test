# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T07:26:06.111509+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0369` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0843` n `13`; crypto_alt avg `-0.1855` n `240`; crypto_major avg `-0.003` n `8`; equity avg `-0.2931` n `169`; fx avg `-0.0021` n `6`; index avg `-0.0317` n `27`; metal avg `-0.0007` n `21`; unknown avg `0.5594` n `1263`
- 1h: commodity avg `-0.0675` n `13`; crypto_alt avg `-0.1603` n `240`; crypto_major avg `-0.1401` n `8`; equity avg `-0.1206` n `169`; fx avg `0.0467` n `6`; index avg `-0.0086` n `27`; metal avg `-0.0804` n `21`; unknown avg `163.7979` n `1251`
- 4h: commodity avg `-0.1178` n `13`; crypto_alt avg `-0.6741` n `240`; crypto_major avg `-1.2251` n `8`; equity avg `-1.2899` n `169`; fx avg `0.047` n `6`; index avg `-0.1882` n `27`; metal avg `-0.4453` n `21`; unknown avg `168.9764` n `1217`
- 24h: commodity avg `-0.4932` n `13`; crypto_alt avg `-1.1463` n `240`; crypto_major avg `-1.9807` n `8`; equity avg `-2.1439` n `169`; fx avg `-0.0497` n `6`; index avg `-0.3198` n `27`; metal avg `-0.8567` n `21`; unknown avg `420.017` n `1008`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1068`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0906`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0847`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0789`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0785`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0657`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
