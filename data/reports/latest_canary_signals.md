# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T18:22:31.426492+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0068` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.023` n `13`; crypto_alt avg `0.0682` n `240`; crypto_major avg `0.1109` n `8`; equity avg `-0.0529` n `170`; fx avg `-0.0063` n `6`; index avg `-0.001` n `27`; metal avg `0.0088` n `21`; unknown avg `0.0523` n `1280`
- 1h: commodity avg `0.0879` n `13`; crypto_alt avg `0.0944` n `240`; crypto_major avg `-0.2612` n `8`; equity avg `0.0184` n `170`; fx avg `-0.02` n `6`; index avg `0.0187` n `27`; metal avg `-0.0564` n `21`; unknown avg `1.1485` n `1264`
- 4h: commodity avg `0.1721` n `13`; crypto_alt avg `-0.912` n `240`; crypto_major avg `-1.0251` n `8`; equity avg `-0.7724` n `170`; fx avg `-0.0217` n `6`; index avg `-0.0183` n `27`; metal avg `-0.2873` n `21`; unknown avg `-0.5948` n `1252`
- 24h: commodity avg `0.8714` n `13`; crypto_alt avg `-1.9968` n `240`; crypto_major avg `-4.6294` n `8`; equity avg `0.2569` n `170`; fx avg `-0.0717` n `6`; index avg `0.0272` n `27`; metal avg `-0.8304` n `21`; unknown avg `1.6747` n `1145`

## Correlations

- flow_alert_score -> metal_forward_1h_return_pct: corr `0.2386`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.2378`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1114`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0559`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0547`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0545`, n `668`, weak_sample_signal
