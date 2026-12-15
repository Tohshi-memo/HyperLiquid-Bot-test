# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T18:22:29.142118+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_crypto_metal_divergence: score `1.7965` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `1.66` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0241` n `13`; crypto_alt avg `-0.0357` n `240`; crypto_major avg `-0.0773` n `8`; equity avg `-0.555` n `169`; fx avg `0.0094` n `6`; index avg `-0.0639` n `27`; metal avg `-0.0684` n `21`; unknown avg `1.2773` n `1280`
- 1h: commodity avg `0.0148` n `13`; crypto_alt avg `1.2768` n `240`; crypto_major avg `1.9302` n `8`; equity avg `0.2702` n `169`; fx avg `0.0273` n `6`; index avg `0.0441` n `27`; metal avg `0.1337` n `21`; unknown avg `1.7788` n `1264`
- 4h: commodity avg `-0.2809` n `13`; crypto_alt avg `0.0808` n `240`; crypto_major avg `1.0524` n `8`; equity avg `0.0119` n `169`; fx avg `0.0526` n `6`; index avg `-0.0745` n `27`; metal avg `0.3` n `21`; unknown avg `30.1025` n `1252`
- 24h: commodity avg `-0.5434` n `13`; crypto_alt avg `-1.7291` n `240`; crypto_major avg `-0.7954` n `8`; equity avg `-0.379` n `169`; fx avg `0.2861` n `6`; index avg `-0.1512` n `27`; metal avg `0.5089` n `21`; unknown avg `33.1008` n `1115`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1536`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1415`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1241`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1148`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1138`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
