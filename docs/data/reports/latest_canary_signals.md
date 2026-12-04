# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T08:22:34.224947+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.6502` - Index perps are stronger than crypto majors; possible risk-on canary.
- 1h_index_leads_crypto: score `1.3348` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0504` n `13`; crypto_alt avg `-0.4831` n `240`; crypto_major avg `-0.6025` n `8`; equity avg `0.0854` n `169`; fx avg `-0.0006` n `6`; index avg `0.0115` n `27`; metal avg `0.0749` n `21`; unknown avg `0.0515` n `1217`
- 1h: commodity avg `-0.0996` n `13`; crypto_alt avg `-0.9709` n `240`; crypto_major avg `-1.3359` n `8`; equity avg `-0.1` n `169`; fx avg `0.0291` n `6`; index avg `-0.0011` n `27`; metal avg `0.0896` n `21`; unknown avg `3.7368` n `1177`
- 4h: commodity avg `-0.1956` n `13`; crypto_alt avg `-1.4685` n `240`; crypto_major avg `-1.7613` n `8`; equity avg `-1.1183` n `169`; fx avg `0.0781` n `6`; index avg `-0.1111` n `27`; metal avg `-0.3568` n `21`; unknown avg `12.8094` n `1155`
- 24h: commodity avg `-0.541` n `13`; crypto_alt avg `-2.4226` n `240`; crypto_major avg `-3.6579` n `8`; equity avg `-2.5173` n `169`; fx avg `-0.0109` n `6`; index avg `-0.3406` n `27`; metal avg `-0.6969` n `21`; unknown avg `439.3642` n `976`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1057`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0664`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0632`, n `668`, weak_sample_signal
