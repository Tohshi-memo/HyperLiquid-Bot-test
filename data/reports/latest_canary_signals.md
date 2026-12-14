# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-14T10:22:32.455684+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1635` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0445` n `13`; crypto_alt avg `-0.1989` n `240`; crypto_major avg `-0.1767` n `8`; equity avg `-0.5359` n `169`; fx avg `0.0049` n `6`; index avg `-0.0623` n `27`; metal avg `-0.0886` n `21`; unknown avg `-0.0021` n `1277`
- 1h: commodity avg `0.1123` n `13`; crypto_alt avg `-0.0563` n `240`; crypto_major avg `-0.2142` n `8`; equity avg `-0.6341` n `169`; fx avg `0.0128` n `6`; index avg `-0.0711` n `27`; metal avg `-0.1453` n `21`; unknown avg `0.1369` n `1259`
- 4h: commodity avg `-0.0636` n `13`; crypto_alt avg `-0.9127` n `240`; crypto_major avg `-1.209` n `8`; equity avg `-0.369` n `169`; fx avg `0.0561` n `6`; index avg `-0.0455` n `27`; metal avg `-0.35` n `21`; unknown avg `48.7286` n `1061`
- 24h: commodity avg `0.2737` n `13`; crypto_alt avg `-0.5594` n `240`; crypto_major avg `-1.1182` n `8`; equity avg `-1.1521` n `169`; fx avg `0.0229` n `6`; index avg `-0.1027` n `27`; metal avg `-0.6729` n `21`; unknown avg `0.2534` n `982`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1677`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1154`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1011`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
