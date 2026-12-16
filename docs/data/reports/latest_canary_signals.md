# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T09:22:31.142845+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.8094` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.5198` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.1454` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0332` n `13`; crypto_alt avg `-0.2938` n `240`; crypto_major avg `-0.5086` n `8`; equity avg `0.0228` n `169`; fx avg `0.0339` n `6`; index avg `0.015` n `27`; metal avg `-0.0554` n `21`; unknown avg `0.0644` n `1276`
- 1h: commodity avg `-0.0968` n `13`; crypto_alt avg `-0.6906` n `240`; crypto_major avg `-1.126` n `8`; equity avg `0.0506` n `169`; fx avg `0.0403` n `6`; index avg `0.0194` n `27`; metal avg `-0.1695` n `21`; unknown avg `0.1769` n `1238`
- 4h: commodity avg `-0.0952` n `13`; crypto_alt avg `-1.3054` n `240`; crypto_major avg `-1.8439` n `8`; equity avg `-0.3241` n `169`; fx avg `0.0455` n `6`; index avg `-0.0345` n `27`; metal avg `-0.3907` n `21`; unknown avg `0.3685` n `1186`
- 24h: commodity avg `-0.0481` n `13`; crypto_alt avg `0.0753` n `240`; crypto_major avg `0.0188` n `8`; equity avg `0.4627` n `169`; fx avg `0.1558` n `6`; index avg `-0.056` n `27`; metal avg `-0.3775` n `21`; unknown avg `0.2554` n `1142`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1852`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1622`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1568`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.133`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1325`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1268`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1089`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.091`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
