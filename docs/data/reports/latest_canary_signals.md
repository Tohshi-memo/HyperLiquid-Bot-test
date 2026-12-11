# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T14:07:30.489276+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.8025` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.2201` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0739` n `13`; crypto_alt avg `-0.1733` n `240`; crypto_major avg `-0.4046` n `8`; equity avg `-0.0459` n `169`; fx avg `-0.0048` n `6`; index avg `-0.0061` n `27`; metal avg `-0.0953` n `21`; unknown avg `0.794` n `1259`
- 1h: commodity avg `-0.1845` n `13`; crypto_alt avg `-0.3781` n `240`; crypto_major avg `-0.6637` n `8`; equity avg `-0.0345` n `169`; fx avg `-0.0456` n `6`; index avg `-0.0108` n `27`; metal avg `-0.1549` n `21`; unknown avg `0.8421` n `1259`
- 4h: commodity avg `-0.2429` n `13`; crypto_alt avg `0.1314` n `240`; crypto_major avg `-1.1417` n `8`; equity avg `0.6608` n `169`; fx avg `-0.0639` n `6`; index avg `0.0784` n `27`; metal avg `-0.1616` n `21`; unknown avg `0.7514` n `1247`
- 24h: commodity avg `-1.0748` n `13`; crypto_alt avg `-1.901` n `240`; crypto_major avg `-3.8177` n `8`; equity avg `-2.512` n `169`; fx avg `-0.077` n `6`; index avg `-0.4137` n `27`; metal avg `-0.7399` n `21`; unknown avg `3.2502` n `998`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1778`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1406`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1203`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1121`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1108`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0913`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0887`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0853`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0833`, n `668`, weak_sample_signal
