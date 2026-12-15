# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T02:22:27.719021+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.5623` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.4585` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0722` n `13`; crypto_alt avg `-0.3014` n `240`; crypto_major avg `-0.3832` n `8`; equity avg `0.0256` n `169`; fx avg `0.0074` n `6`; index avg `0.0102` n `27`; metal avg `-0.0303` n `21`; unknown avg `-0.1671` n `1277`
- 1h: commodity avg `0.0395` n `13`; crypto_alt avg `-0.2675` n `240`; crypto_major avg `-0.2635` n `8`; equity avg `-0.0291` n `169`; fx avg `0.0014` n `6`; index avg `-0.0141` n `27`; metal avg `-0.0315` n `21`; unknown avg `-0.5695` n `1263`
- 4h: commodity avg `-0.0381` n `13`; crypto_alt avg `-1.6539` n `240`; crypto_major avg `-1.5652` n `8`; equity avg `-0.5716` n `169`; fx avg `0.0677` n `6`; index avg `-0.1067` n `27`; metal avg `-0.0029` n `21`; unknown avg `-0.5676` n `1243`
- 24h: commodity avg `-0.3289` n `13`; crypto_alt avg `-4.474` n `240`; crypto_major avg `-3.8842` n `8`; equity avg `-2.0907` n `169`; fx avg `0.0261` n `6`; index avg `-0.2681` n `27`; metal avg `-0.7536` n `21`; unknown avg `252.9831` n `987`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1707`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1461`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1277`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.122`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.121`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1132`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1089`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
