# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T01:02:44.174644+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.61` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0516` n `13`; crypto_alt avg `-0.1991` n `240`; crypto_major avg `-0.2365` n `8`; equity avg `-0.1268` n `206`; fx avg `-0.0059` n `6`; index avg `-0.0208` n `27`; metal avg `0.0756` n `21`; unknown avg `0.9248` n `1376`
- 1h: commodity avg `0.0205` n `13`; crypto_alt avg `-0.1822` n `240`; crypto_major avg `-0.2114` n `8`; equity avg `-0.1497` n `206`; fx avg `-0.0121` n `6`; index avg `-0.0249` n `27`; metal avg `0.103` n `21`; unknown avg `0.4104` n `1374`
- 4h: commodity avg `-0.0763` n `13`; crypto_alt avg `0.6922` n `240`; crypto_major avg `0.4115` n `8`; equity avg `0.0639` n `206`; fx avg `-0.0308` n `6`; index avg `-0.017` n `27`; metal avg `0.2005` n `21`; unknown avg `-0.1284` n `1318`
- 24h: commodity avg `-0.3538` n `13`; crypto_alt avg `-1.178` n `240`; crypto_major avg `-1.1559` n `8`; equity avg `-0.5979` n `206`; fx avg `-0.0056` n `6`; index avg `0.0043` n `27`; metal avg `-0.1684` n `21`; unknown avg `10.0431` n `933`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1197`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1015`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0905`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0842`, n `668`, weak_sample_signal
