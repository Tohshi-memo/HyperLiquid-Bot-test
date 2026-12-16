# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T09:07:42.768477+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.2689` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0212` n `13`; crypto_alt avg `-0.1709` n `240`; crypto_major avg `-0.4032` n `8`; equity avg `-0.0907` n `169`; fx avg `0.0056` n `6`; index avg `-0.0055` n `27`; metal avg `-0.0671` n `21`; unknown avg `0.1753` n `1264`
- 1h: commodity avg `-0.0826` n `13`; crypto_alt avg `-0.512` n `240`; crypto_major avg `-0.666` n `8`; equity avg `0.0522` n `169`; fx avg `0.0195` n `6`; index avg `0.0137` n `27`; metal avg `-0.1663` n `21`; unknown avg `0.2357` n `1242`
- 4h: commodity avg `-0.0209` n `13`; crypto_alt avg `-0.9217` n `240`; crypto_major avg `-1.294` n `8`; equity avg `-0.165` n `169`; fx avg `-0.0022` n `6`; index avg `-0.0251` n `27`; metal avg `-0.3023` n `21`; unknown avg `0.3463` n `1188`
- 24h: commodity avg `-0.001` n `13`; crypto_alt avg `0.5584` n `240`; crypto_major avg `0.4416` n `8`; equity avg `0.246` n `169`; fx avg `0.1097` n `6`; index avg `-0.093` n `27`; metal avg `-0.3701` n `21`; unknown avg `44.1285` n `1144`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1799`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1596`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.157`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1334`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1293`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1241`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1086`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.092`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
