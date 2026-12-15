# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T17:37:30.621037+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1159` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0066` n `13`; crypto_alt avg `-0.0403` n `240`; crypto_major avg `0.057` n `8`; equity avg `-0.0023` n `169`; fx avg `-0.0077` n `6`; index avg `-0.0079` n `27`; metal avg `0.0131` n `21`; unknown avg `-0.2485` n `1278`
- 1h: commodity avg `-0.0558` n `13`; crypto_alt avg `-0.4353` n `240`; crypto_major avg `0.1323` n `8`; equity avg `-0.1254` n `169`; fx avg `0.0016` n `6`; index avg `-0.0437` n `27`; metal avg `0.067` n `21`; unknown avg `-0.6459` n `1264`
- 4h: commodity avg `-0.3447` n `13`; crypto_alt avg `-1.4109` n `240`; crypto_major avg `-1.2057` n `8`; equity avg `-0.0916` n `169`; fx avg `0.0244` n `6`; index avg `-0.0898` n `27`; metal avg `0.1513` n `21`; unknown avg `29.795` n `1252`
- 24h: commodity avg `-0.53` n `13`; crypto_alt avg `-3.1894` n `240`; crypto_major avg `-2.936` n `8`; equity avg `-0.479` n `169`; fx avg `0.2492` n `6`; index avg `-0.1721` n `27`; metal avg `0.4109` n `21`; unknown avg `33.2912` n `1113`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1575`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1435`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1198`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1184`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1178`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1156`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.11`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1004`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0977`, n `668`, weak_sample_signal
